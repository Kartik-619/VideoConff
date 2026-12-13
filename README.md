# SPHINX (VideoConff)

SPHINX is a real-time video conferencing web app built as a B.Tech capstone project. It supports authenticated meetings with lobby flow, WebRTC media over a mediasoup SFU, in-room chat, and meeting history.

## What This Project Includes

- User auth with NextAuth (email/password + Google OAuth)
- Meeting lifecycle: create, join by code/link, lobby, start, leave, end
- Real-time room signaling over WebSocket
- Media transport with mediasoup (SFU) for audio/video
- In-room controls: mute/unmute, camera on/off, screen share, chat, leave/end
- Meeting history dashboard (hosted/joined meetings)
- PostgreSQL persistence via Prisma
- Redis-backed live meeting state (participants/status)
- 3D landing background using React Three Fiber

## Tech Stack

### Frontend / App
- Next.js 16 (App Router), React 19, TypeScript
- NextAuth v4
- Tailwind CSS + Framer Motion + Lucide/React Icons
- mediasoup-client

### Backend / Realtime
- Node.js + Express + `ws` WebSocket server
- mediasoup (worker/router/WebRtcTransport)
- Prisma Client + PostgreSQL
- Redis (`ioredis`)
- JWT verification for WS access

## Repository Structure

```text
app/                 Next.js App Router pages, UI components, API routes
backend/             Signaling server + mediasoup setup (separate Node service)
lib/                 Shared frontend/server utilities (auth, prisma, redis)
prisma/              Prisma schema and migrations
public/              Static assets (including 3D background texture)
docs/                Project documentation (frontend/backend)
```

## Core Flows

1. User signs up/logs in.
2. Host creates a meeting (`/api/meeting/create`) and gets a meeting code/ID.
3. Participants join via code or invite link (`/join` -> `/api/meeting/join`).
4. Lobby (`/meeting/[meetingId]`) shows participants and waits for host to start.
5. Room (`/meeting/[meetingId]/room`) connects to signaling WS, negotiates mediasoup transports, produces/consumes media, and supports chat.
6. Host ends meeting; participants are notified and redirected.

## Getting Started (Local)

### Prerequisites
- Node.js 20+ (project also builds with Node 22 in Docker)
- PostgreSQL
- Redis

### 1. Install dependencies

```bash
# frontend/app
npm install

# signaling backend
cd backend
npm install
```

### 2. Configure environment

Create a `.env` in the project root (used by Next.js/Prisma and backend dotenv loading):

```env
# Database
DATABASE_URL="postgresql://USER:PASSWORD@HOST:PORT/DB"

# NextAuth
NEXTAUTH_URL="http://localhost:3000"
NEXTAUTH_SECRET="your-secret"

# Google OAuth (optional but supported)
GOOGLE_CLIENT_ID="..."
GOOGLE_CLIENT_SECRET="..."

# Redis
REDIS_URL="redis://localhost:6379"

# App <-> signaling backend
NEXT_PUBLIC_BACKEND_URL="http://localhost:8080"
```

### 3. Set up database

```bash
npx prisma generate
npx prisma migrate deploy
```

### 4. Run the app

```bash
# terminal 1: Next.js app
npm run dev

# terminal 2: signaling backend
cd backend
npm run dev
```

- Frontend: `http://localhost:3000`
- Signaling server: `http://localhost:8080`

## Scripts

### Root (`package.json`)
- `npm run dev` - start Next.js dev server
- `npm run build` - `prisma generate && next build`
- `npm run start` - start Next.js production server
- `npm run lint` - run ESLint

### Backend (`backend/package.json`)
- `npm run dev` - run signaling server with `ts-node`
- `npm run build` - compile TypeScript
- `npm run start` - run compiled signaling server

## API / Realtime Surface (High Level)

- Auth: `/api/auth/[...nextauth]`, `/api/signup`, `/api/ws-token`
- Meetings: `/api/meeting/create|join|start|end|leave|history`
- Meeting state: `/api/meeting/[meetingId]`, `/status/[meetingId]`, `[meetingId]/participants`, `[meetingId]/count`
- Signaling WS messages: `join`, `createTransport`, `connectTransport`, `producer`, `consumer`, `resumeConsumer`, `chatMessage`, `syncProducers` (plus server events like `joined`, `producer`, `consumerCreated`, `lobbyUpdate`, `meetingStarted/Ended`)

## Deployment Notes

- Frontend is configured for Next.js deployment (includes `vercel.json`).
- Backend is containerized (`Dockerfile`) and can be deployed as a WebSocket service (e.g. Render).
- Redis can be hosted separately (e.g. Upstash). `HOSTING_README.md` contains an earlier hosting outline.
- For production WebRTC, configure proper public `announcedIp`/RTC networking in `backend/mediasoup/webrtc.ts` and open the required UDP/TCP ports.

## Documentation

- `docs/frontend.md` - frontend pages, UI structure, client hooks, and API usage
- `docs/backend.md` - signaling server, mediasoup, data model, Redis/DB responsibilities

## Known Notes / Current Limitations

- WebRTC server announces `127.0.0.1` by default (local-dev friendly; needs production network config).
- Screen sharing works by producing an additional video track, but explicit producer-replacement/stop signaling is minimal.
- Some UI controls/placeholders exist (e.g. layout toggle component) while the room page uses its own control bar.
- No automated test suite is configured in this repo yet.
