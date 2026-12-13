# Frontend Documentation

## Overview

The frontend is a Next.js 16 App Router application (`app/`) that provides authentication, meeting management UI, lobby/room experiences, and client-side mediasoup signaling integration.

## Tech & Libraries

- Next.js 16 + React 19 + TypeScript
- NextAuth (`useSession`, `SessionProvider`) for auth state
- Tailwind CSS for styling (`app/globals.css`, Tailwind config)
- Framer Motion for auth page animations
- `mediasoup-client` for WebRTC transport/producer/consumer handling
- `react-hot-toast` for notifications
- `lucide-react` / `react-icons` for icons
- Three.js + `@react-three/fiber` + `@react-three/drei` for landing background

## App Structure

```text
app/
  layout.tsx                 Root layout, session provider, navbar/background
  page.tsx                   Home (hero landing)
  login/page.tsx             Credentials + Google login
  signup/page.tsx            Signup form + Google signup
  join/page.tsx              Join by meeting code or invite link
  dashboard/page.tsx         Meeting history
  profile/page.tsx           Account/profile view
  about/page.tsx             Product/project description
  meeting/
    layout.tsx               Meeting-specific layout/background overlay
    [meetingId]/page.tsx     Lobby
    [meetingId]/room/page.tsx  Active meeting room
    [meetingId]/room/hooks/  Media + mediasoup + websocket hooks
  components/                Shared UI (navbar, controls, video tiles, 3D bg)
  api/                     Next.js route handlers (auth/meeting/ws-token)
```

## Routing & Pages

### Public / General
- `/` - landing hero with "Create New Meeting" and "Join Existing Meeting" actions (`app/landing/components/HeroLanding.tsx`)
- `/about` - static product/capstone overview
- `/login` - credentials login + Google sign-in; supports `?redirect=join|create`
- `/signup` - client-side validated signup, then redirects to login

### Authenticated User Areas
- `/dashboard` - fetches `/api/meeting/history` and lists hosted/joined meetings
- `/profile` - displays session user info and logout
- `/join` - accepts meeting code, full invite URL, or raw meeting ID and routes to lobby

### Meeting Flow
- `/meeting/[meetingId]` (Lobby)
  - Fetches meeting details from `/api/meeting/[meetingId]`
  - Opens a lobby WebSocket connection for realtime participant updates
  - Polls meeting details every 10s as a fallback
  - Host can start meeting (`/api/meeting/start`)
  - Participants auto-navigate to room on `meetingStarted`
- `/meeting/[meetingId]/room` (Room)
  - Requests camera/mic permissions
  - Connects to signaling server via WS token
  - Negotiates mediasoup transports and media producers/consumers
  - Renders local + remote video tiles
  - Supports chat, mute/camera toggle, screen share, leave/end

## UI Composition

### Layout / Shell
- `app/layout.tsx`
  - Wraps app in `Providers` (`SessionProvider`)
  - Shows global `Navbar` and `ThreeBackground` except on `/meeting/*`
- `app/meeting/layout.tsx`
  - Adds meeting-specific 3D background + dark overlay

### Shared Components
- `app/components/navbar.tsx` - responsive nav, auth-aware links/actions
- `app/components/ThreeBackground.tsx` + `ModelBackground.tsx` - Three.js canvas background
- `app/components/CallRoom/components/VideoTile.tsx` - video element/avatar fallback tile
- `app/components/CallRoom/components/UserAvatar.tsx` - avatar initials/image
- `app/components/CallRoom/components/callLayout.tsx` - simple grid layout helper
- `app/components/ControlBar.tsx` - reusable control bar component (not the primary control bar used by the room page)

## Client State & Realtime Hooks (Room)

### `useWebSocket.ts`
Responsible for signaling connection lifecycle:
- Fetches short-lived token from `/api/ws-token`
- Opens WS to `NEXT_PUBLIC_BACKEND_URL`
- Sends `join` on open
- Parses server events and dispatches callbacks (`joined`, `producer`, `chatMessage`, etc.)
- Reconnects with exponential backoff (up to max attempts)
- Exposes `connect`, `disconnect`, `sendMessage`

### `useMedia.ts`
Responsible for local media:
- `getUserMedia({ video: true, audio: true })`
- Tracks local stream and mute/camera state
- Toggles audio/video tracks
- Cleans up tracks on exit

### `useMediasoup.ts`
Responsible for mediasoup-client behavior:
- Creates/loads `Device` with router RTP capabilities
- Creates send/recv transports from server-provided params
- Connects transports via WS signaling callbacks
- Produces local tracks
- Consumes remote producers and appends remote `MediaStream`s
- Cleans up producers/consumers/transports

## Frontend <-> API Interactions

### Auth
- `POST /api/signup` - create account
- `GET/POST /api/auth/[...nextauth]` - NextAuth handlers
- `GET /api/ws-token` - signed JWT for signaling WS auth

### Meetings
- `POST /api/meeting/create` - create meeting
- `POST /api/meeting/join` - join by code (validates status/code)
- `GET /api/meeting/[meetingId]` - lobby/meeting details
- `POST /api/meeting/start` - host starts meeting
- `POST /api/meeting/end` - host ends meeting
- `POST /api/meeting/leave` - participant leave (DB + Redis + backend notify)
- `GET /api/meeting/history` - dashboard history

## Styling / UX Notes

- Visual style is a dark/light mixed UI with glassmorphism cards and gradient CTAs.
- Landing/meeting layouts use a 3D spherical background (`/public/B.png` texture).
- Meeting room UI includes a debug overlay (toggle) showing connection/peer/stream state.
- Mobile navbar supports a compact menu after login.

## Frontend Environment Variables

- `NEXT_PUBLIC_BACKEND_URL` - signaling server base URL (HTTP/HTTPS; client converts to WS/WSS)
- `NEXTAUTH_URL`, `NEXTAUTH_SECRET` - NextAuth config
- `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` - Google OAuth
- `DATABASE_URL`, `REDIS_URL` - used by server-side route handlers in the same Next.js app

## Frontend Limitations / TODOs (Observed)

- Room screen-share stop does not explicitly notify backend to close the produced track/producer.
- Some room UX is intentionally minimal (no device picker, no participant list panel, no moderation controls).
- `app/components/ControlBar.tsx` is present but the room page renders its own inline controls.
- No frontend automated tests are configured.
