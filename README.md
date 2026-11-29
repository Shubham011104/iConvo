<p align="center">
  <img src="frontend/public/logo.png" alt="iConvo Logo" width="80" height="80" style="border-radius: 18px;" />
</p>

<h1 align="center">iConvo</h1>

<p align="center">
<<<<<<< HEAD
  A real-time chat application  — built with the MERN stack, Socket.IO &amp; Clerk.
=======
  A real-time chat application — built with the MERN stack, Socket.IO &amp; Clerk.
>>>>>>> 0b2522127771e66f08d3297aa767ce8dda3e3970
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white" alt="React 19" />
  <img src="https://img.shields.io/badge/Express-5-000000?logo=express&logoColor=white" alt="Express 5" />
  <img src="https://img.shields.io/badge/MongoDB-Mongoose_9-47A248?logo=mongodb&logoColor=white" alt="MongoDB" />
  <img src="https://img.shields.io/badge/Socket.IO-4-010101?logo=socket.io&logoColor=white" alt="Socket.IO" />
  <img src="https://img.shields.io/badge/Clerk-Auth-6C47FF?logo=clerk&logoColor=white" alt="Clerk" />
  <img src="https://img.shields.io/badge/Docker-Ready-2496ED?logo=docker&logoColor=white" alt="Docker" />
</p>

---

## ✨ Features

- **Real-Time Messaging** — Instant one-on-one text, image, and video messaging via WebSockets (Socket.IO)
- **Online Presence** — Live green-dot indicators showing who's currently online
- **Media Sharing** — Upload and share images & videos with cloud CDN delivery (ImageKit)
- **Clerk Authentication** — Secure sign-in/sign-up with OAuth, SSO, and email/password out of the box
- **Conversation Sidebar** — Recent chats sorted by last message, plus a full user directory with search
- **Theme Customization** — Light/dark mode toggle with 11 accent color presets (Sky, Spotify, Netflix, Discord, and more)
- **Wallpaper Picker** — 13 selectable wallpaper backgrounds (landscapes, gradients, macOS-inspired)
- **Keyboard Sounds** — Toggleable typewriter keystroke sound effects for a tactile feel
- **Responsive Design** — Fully mobile-friendly with sidebar ↔ chat navigation on small screens
- **Docker Deployment** — Multi-stage Dockerfile for a single-container production build

---

## 🛠️ Tech Stack

| Layer | Technologies |
|---|---|
| **Frontend** | React 19, Vite 8, Tailwind CSS 4, HeroUI, Zustand, React Router 8, Lucide Icons |
| **Backend** | Node.js 22, Express 5, Mongoose 9, Socket.IO 4, Multer |
| **Auth** | Clerk (React SDK + Express middleware + Webhooks) |
| **Database** | MongoDB (Atlas or local) |
| **Media** | ImageKit (upload + on-the-fly CDN transforms) |
| **DevOps** | Docker (multi-stage build), Cron keep-alive |

---

## 📁 Project Structure

```
iConvo/
├── Dockerfile                        # Multi-stage production build
├── .dockerignore
│
├── backend/
│   ├── package.json
│   └── src/
│       ├── index.js                  # Express server entry point
│       ├── controllers/
│       │   ├── auth.controller.js    # Auth check handler
│       │   └── message.controller.js # Users, conversations, messages, send
│       ├── lib/
│       │   ├── cron.js               # Health-check keep-alive job
│       │   ├── db.js                 # MongoDB connection
│       │   ├── imagekit.js           # ImageKit upload helper
│       │   └── socket.js            # Socket.IO server + online tracking
│       ├── middleware/
│       │   ├── auth.middleware.js    # Clerk session verification
│       │   └── upload.middleware.js  # Multer config (25 MB, image/video only)
│       ├── models/
│       │   ├── message.model.js     # Message schema
│       │   └── user.model.js        # User schema
│       ├── routes/
│       │   ├── auth.route.js
│       │   └── message.route.js
│       ├── seeds/
│       │   └── user.seed.js         # Dev seed script
│       └── webhooks/
│           └── clerk.webhook.js     # Clerk user sync webhook
│
└── frontend/
    ├── package.json
    ├── vite.config.js
    └── src/
        ├── main.jsx                  # React entry + providers
        ├── App.jsx                   # Router + auth guards
        ├── components/
        │   ├── chat/                 # ChatSidebar, ChatHeader, ChatComposer,
        │   │                         # MessageList, MessageBubble, etc.
        │   └── auth/                 # AuthHeader, AuthHeroPanel, AuthActionPanel
        ├── context/                  # ThemeContext, WallpaperContext
        ├── hooks/                    # useSelectedConversation, useKeyboardSound,
        │                             # useScrollToBottom, useMediaQuery
        ├── store/
        │   ├── useAuthStore.js       # Auth + socket state (Zustand)
        │   └── useChatStore.js       # Chat + messaging state (Zustand)
        ├── data/                     # Theme presets, wallpaper catalog
        ├── lib/                      # Axios instance, ImageKit transforms, utils
        ├── pages/                    # ChatPage, AuthPage
        └── styles/                   # HeroUI theme preset CSS
```

---

## 🚀 Getting Started

### Prerequisites

- **Node.js** ≥ 22
- **MongoDB** — local instance or [MongoDB Atlas](https://www.mongodb.com/atlas) cluster
- **Clerk** account — [clerk.com](https://clerk.com) (free tier works)
- **ImageKit** account *(optional, for media uploads)* — [imagekit.io](https://imagekit.io)

### 1. Clone the Repository

```bash
git clone https://github.com/Shubham011104/iConvo.git
cd iConvo
```

### 2. Set Up Environment Variables

**Backend** — create `backend/.env`:

```env
PORT=3000
MONGO_URI=mongodb+srv://<user>:<password>@cluster.mongodb.net/iconvo
FRONTEND_URL=http://localhost:5173
CLERK_WEBHOOK_SIGNING_SECRET=whsec_...
IMAGEKIT_PRIVATE_KEY=private_...        # optional
```

**Frontend** — create `frontend/.env`:

```env
VITE_CLERK_PUBLISHABLE_KEY=pk_test_...
VITE_API_URL=http://localhost:3000/api
```

### 3. Set Up Clerk Webhook

1. Go to your [Clerk Dashboard](https://dashboard.clerk.com) → **Webhooks**.
2. Create a new endpoint pointing to `https://your-domain.com/api/webhooks/clerk`.
3. Subscribe to events: `user.created`, `user.updated`, `user.deleted`.
4. Copy the **Signing Secret** into `CLERK_WEBHOOK_SIGNING_SECRET` in `backend/.env`.

> **Tip:** For local development, use [ngrok](https://ngrok.com) to expose your backend and use the ngrok URL as the webhook endpoint.

### 4. Install Dependencies

```bash
# Backend
cd backend
npm install

# Frontend
cd ../frontend
npm install
```

### 5. Seed the Database *(optional)*

```bash
cd backend
npm run db:seed
```

### 6. Start Development Servers

```bash
# Terminal 1 — Backend
cd backend
npm run dev

# Terminal 2 — Frontend
cd frontend
npm run dev
```

The app will be available at **http://localhost:5173**.

---

## 🐳 Docker Deployment

Build and run the entire app as a single container:

```bash
# Build the image
docker build \
  --build-arg VITE_CLERK_PUBLISHABLE_KEY=pk_test_... \
  -t iconvo .

# Run it
docker run -d \
  -p 3001:3001 \
  -e PORT=3001 \
  -e MONGO_URI=mongodb+srv://... \
  -e FRONTEND_URL=https://your-domain.com \
  -e CLERK_WEBHOOK_SIGNING_SECRET=whsec_... \
  -e IMAGEKIT_PRIVATE_KEY=private_... \
  --name iconvo \
  iconvo
```

The multi-stage Dockerfile:
1. **Stage 1** — builds the Vite SPA into static assets
2. **Stage 2** — prepares the Express backend
3. **Stage 3** — combines both into a slim production image with only production dependencies

Express serves the SPA as static files, so only **one container and one port** is needed.

---

## 🔌 API Endpoints

All `/api/messages/*` routes require authentication.

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/auth/check` | Verify session & return user profile |
| `GET` | `/api/messages/users` | List all users (except self) |
| `GET` | `/api/messages/conversations` | List conversations sorted by recency |
| `GET` | `/api/messages/:id` | Get message history with a user |
| `POST` | `/api/messages/send/:id` | Send a message (text and/or media via `multipart/form-data`) |
| `POST` | `/api/webhooks/clerk` | Clerk webhook receiver (user sync) |
| `GET` | `/health` | Health check endpoint |

---

## 🔒 Security

- **Authentication** — handled entirely by Clerk; no passwords stored in the app database
- **Webhook Verification** — Clerk payloads are verified with HMAC signatures via `verifyWebhook()`
- **Protected Routes** — every API route verifies the Clerk session token before processing
- **CORS** — restricted to the configured frontend origin
- **File Validation** — Multer enforces 25 MB limit and allows only `image/*` and `video/*` MIME types
- **Data Privacy** — internal `clerkId` is stripped from all API responses
- **Docker** — production container runs as a non-root `node` user

---

## 🎨 Customization

### Accent Themes

Choose from 11 color presets via the palette icon in the chat header:

`Default` · `Sky` · `Lavender` · `Mint` · `Netflix` · `Uber` · `Spotify` · `Coinbase` · `Airbnb` · `Discord` · `Rabbit`

### Wallpapers

Pick from 13 backgrounds via the image icon in the chat header — landscapes (Iceland, Redwoods, San Francisco, etc.), macOS-inspired scenes, and smooth radial gradients.

### Sound Effects

Toggle keyboard sounds on/off from the volume icon. The preference is persisted across sessions.

---

## 📜 Scripts

### Backend

| Script | Command | Description |
|---|---|---|
| Dev server | `npm run dev` | Start with nodemon (auto-reload) |
| Production | `npm start` | Start with node |
| Build | `npm run build` | Copy src → dist |
| Seed DB | `npm run db:seed` | Populate database with sample users |

### Frontend

| Script | Command | Description |
|---|---|---|
| Dev server | `npm run dev` | Start Vite dev server |
| Build | `npm run build` | Production build |
| Preview | `npm run preview` | Preview the production build locally |
| Lint | `npm run lint` | Run ESLint |

---

## 🏗️ Architecture Overview

```
┌─────────────────────────────────────────────────────┐
│                    Browser (Client)                  │
│  React 19 + Zustand + Socket.IO Client + HeroUI     │
└──────────┬──────────────────────┬───────────────────┘
           │  HTTP (REST API)     │  WebSocket
           ▼                      ▼
┌──────────────────────────────────────────────────────┐
│                 Express 5 Server                     │
│  ┌────────────┐  ┌──────────────┐  ┌──────────────┐ │
│  │ REST Routes │  │ Socket.IO    │  │ Clerk        │ │
│  │ /api/auth   │  │ Server       │  │ Webhook      │ │
│  │ /api/msgs   │  │ (presence +  │  │ Handler      │ │
│  │             │  │  msg relay)  │  │              │ │
│  └──────┬──────┘  └──────┬──────┘  └──────┬───────┘ │
└─────────┼────────────────┼────────────────┼─────────┘
          │                │                │
          ▼                ▼                ▼
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│   MongoDB    │  │   ImageKit   │  │    Clerk     │
│  (Users +    │  │  (Media CDN) │  │  (Auth)      │
│   Messages)  │  │              │  │              │
└──────────────┘  └──────────────┘  └──────────────┘
```

---

## 📄 License

This project is for educational and portfolio purposes.

---

<p align="center">
  Built with ❤️ using React, Express, MongoDB, Socket.IO &amp; Clerk
</p>
