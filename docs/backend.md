# Backend Documentation

## Overview

The backend realtime layer is a separate Node.js service in `backend/` that handles:
- WebSocket signaling for meeting rooms
- mediasoup SFU media routing (workers, routers, transports, producers, consumers)
- In-memory room/peer state
- Redis participant presence (shared with Next.js API routes)
- Meeting lifecycle notifications (`/startMeeting`, `/endMeeting`, `/leave`)

The Next.js app also contains server-side API routes (`app/api/*`) that manage auth, meeting persistence, and meeting state in Postgres/Redis. Together these form the backend of the system.

## Backend Components

### 1. Signaling Server (`backend/signaling/server.ts`)
- Express app + `ws` WebSocket server on the same HTTP server
- CORS enabled for frontend origin(s)
- Loads env via `dotenv` before other imports

#### HTTP Endpoints
- `GET /` - health text (`Backend running`)
- `GET /api/health` - JSON health/status
- `POST /startMeeting` - broadcasts `meetingStarted` to peers in room
- `POST /endMeeting` - broadcasts `meetingEnded`, closes peer resources, deletes room/Redis participants
- `POST /leave` - removes a user's peer connections from a room and updates Redis/lobby

#### WS Auth / Connection
- Client connects to `ws(s)://<backend>?token=<jwt>`
- Token is a short-lived JWT minted by Next.js (`/api/ws-token`)
- Server verifies token using `NEXTAUTH_SECRET` and resolves the user from Prisma

### 2. Mediasoup Layer (`backend/mediasoup/*`)
- `worker.ts` - creates a singleton mediasoup worker (`rtcMinPort=10000`, `rtcMaxPort=59999`)
- `router.ts` - creates router with audio/video codecs (Opus, VP8, H264)
- `transport.ts` - creates WebRTC transport on router/WebRtcServer
- `webrtc.ts` - creates mediasoup `WebRtcServer` (UDP/TCP listen infos; currently announces `127.0.0.1`)

### 3. Shared Data Clients
- `backend/lib/prisma.ts` - Prisma client for backend service
- `backend/lib/redis.ts` - Redis client for backend service
- `lib/prisma.ts`, `lib/redis.ts`, `lib/auth.ts` - frontend/server-route equivalents

## Data Model (Prisma)

Defined in `prisma/schema.prisma` (PostgreSQL):

### `User`
- `id`, `email` (unique), `name`, `password?`, `provider?`, `image?`, `createdAt`
- Relations: hosted meetings, meeting participations

### `Meeting`
- `id`, `meetingCode` (unique), `hostId`, `status`, `createdAt`, `endedAt?`
- Status enum: `CREATED | LIVE | ENDED`
- Relation: host user, participants

### `MeetingParticipant`
- Join table with role (`HOST | PARTICIPANT`), `joinedAt`, `leftAt?`
- Unique constraint: `(meetingId, userId)`

## Redis Usage (Live State)

Redis is used for real-time meeting presence/state (not long-term history):

- `meeting:{meetingId}:participants` (Set) - active participant user IDs
- `meeting:{meetingId}:host` (String) - host user ID
- `meeting:{meetingId}:status` (String) - `CREATED` / `LIVE` / `ENDED`
- `meeting:{meetingId}:joined:{userId}` (String) - join timestamp (set on join)
- `meeting:{meetingId}:waiting` (Set) - referenced by meeting details route (waiting-room style key; not fully used in current flow)

TTL is applied to core meeting keys in create/join flows (24h).

## Meeting API Routes (Next.js `app/api`)

These routes run on the Next.js server runtime (`nodejs`) and coordinate DB + Redis + signaling backend:

- `POST /api/meeting/create`
  - Auth required
  - Creates unique 6-char meeting code
  - Creates meeting + host participant in DB
  - Seeds Redis host/status/participants keys
- `POST /api/meeting/join`
  - Auth required
  - Validates meeting code and status
  - Promotes `CREATED -> LIVE` on join path (current implementation)
  - Adds user to Redis participants and upserts DB participant record
- `POST /api/meeting/start`
  - Host-only
  - Updates DB/Redis status to `LIVE`
  - Calls signaling backend `/startMeeting`
- `POST /api/meeting/end`
  - Host-only
  - Marks meeting ended in DB
  - Deletes Redis meeting keys
  - Calls signaling backend `/endMeeting`
- `POST /api/meeting/leave`
  - Removes user from Redis participants, sets `leftAt` in DB
  - Calls signaling backend `/leave`
- `GET /api/meeting/history`
  - Returns meetings hosted by or joined by current user
- `GET /api/meeting/[meetingId]`
  - Returns meeting metadata, host, Redis participants, waiting users
- `GET /api/meeting/[meetingId]/participants`
  - Returns participant user records from Redis ID set
- `GET /api/meeting/[meetingId]/count`
  - Returns participant count (`SCARD`)
- `GET /api/meeting/status/[meetingId]`
  - Returns Redis status (DB fallback)
- `GET /api/ws-token`
  - Returns short-lived JWT (`2m`) for WS connection auth

## Signaling Protocol (WebSocket)

### Client -> Server (main messages)
- `join` `{ roomId }`
- `createTransport` `{ direction: 'send' | 'recv' }`
- `connectTransport` `{ transportId, dtlsParameters }`
- `producer` `{ transportId, kind, rtpParameters }`
- `consumer` `{ producerId, kind, transportId, rtpCapabilities }`
- `resumeConsumer` `{ consumerId }`
- `chatMessage` `{ message }`
- `getParticipants` (lobby refresh)
- `syncProducers` (request existing producers)

### Server -> Client (main messages)
- `joined` `{ peerId, hostId }`
- `rtpCapabilities` `{ data }`
- `transportCreated` `{ data: { direction, id, iceParameters, iceCandidates, dtlsParameters } }`
- `transportConnected` `{ transportId }`
- `produced` `{ data: { producerId } }`
- `producer` `{ data: { producerId, kind, peerId/senderPeerId, userId } }`
- `consumerCreated` `{ data: { id, producerId, kind, rtpParameters } }`
- `lobbyUpdate` `{ participants }`
- `chatMessage` `{ data: { message, userId, name, timestamp } }`
- `meetingStarted`
- `meetingEnded`
- `peerLeft` `{ senderPeerId }`

## Room / Peer Lifecycle (Signaling Server)

- Room creation is lazy (`getOrCreateRoom`) and guarded by an in-memory promise lock per room.
- A room contains one mediasoup router, an audio level observer, and a `peers` map.
- Joining user replaces any existing peer connection for the same `userId` (old socket marked replaced, mediasoup resources closed).
- On disconnect (non-replaced socket), server cleans up transports/producers/consumers, removes peer from Redis set, broadcasts lobby update.
- Empty rooms are scheduled for deletion after 30 seconds (timer canceled if someone rejoins).

## Security / Auth Notes

- NextAuth uses JWT sessions and supports Google + credentials providers.
- Credentials login verifies bcrypt-hashed passwords stored in Postgres.
- WS connections require a valid short-lived JWT signed with `NEXTAUTH_SECRET`.
- `NEXTAUTH_SECRET` is required for backend startup.

## Environment Variables (Backend/Server)

- `DATABASE_URL` - Postgres connection for Prisma
- `REDIS_URL` - Redis connection
- `NEXTAUTH_SECRET` - JWT verification/signing secret (shared)
- `NEXTAUTH_URL` - allowed frontend origin in production CORS config
- `NEXT_PUBLIC_BACKEND_URL` - used by Next.js API routes to notify signaling server
- `PORT` - signaling server port (defaults to `8080`)

## Build / Run

```bash
# from backend/
npm install
npm run dev      # ts-node signaling/server.ts
npm run build    # tsc
npm run start    # node dist/signaling/server.js
```

Docker build (root `Dockerfile`) compiles the backend and runs `dist/signaling/server.js`.

## Operational Notes / Limitations

- `backend/mediasoup/webrtc.ts` currently uses `announcedIp: "127.0.0.1"` and fixed port `20000`; production deployment needs correct public IP/DNS and RTC port strategy.
- Room state is in-memory (single process). Horizontal scaling would require shared signaling state and sticky routing.
- There is some protocol duplication/legacy handling (e.g. repeated `rtpCapabilities` sends, both room and socket cleanup paths) that works but can be simplified.
- No automated backend tests are configured.
