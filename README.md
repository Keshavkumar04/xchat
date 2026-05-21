<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=30&duration=3500&pause=900&color=10B981&center=true&vCenter=true&width=720&height=80&lines=xChat;Real-time+messaging%2C+reimagined;1-on-1+chats+%26+group+conversations" alt="xChat" />

### 💬 A full-featured real-time chat application

![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![NextAuth](https://img.shields.io/badge/Auth.js-000000?style=for-the-badge&logo=auth0&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white)
![Pusher](https://img.shields.io/badge/Pusher-300D4F?style=for-the-badge&logo=pusher&logoColor=white)
![Cloudinary](https://img.shields.io/badge/Cloudinary-3448C5?style=for-the-badge&logo=cloudinary&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)

<a href="https://xchat-cyan.vercel.app">
  <img src="https://img.shields.io/badge/Live_Demo-xchat--cyan.vercel.app-10B981?style=for-the-badge&logo=vercel&logoColor=white" alt="Live Demo" />
</a>

</div>

---

## 🧭 Overview

**xChat** is a real-time messaging application with the features you'd expect from a modern chat app: instant 1-on-1 and group conversations, online presence, read receipts, and image sharing. It uses **Pusher** for real-time delivery and a complete authentication flow with email verification and password reset.

## ✨ Features

- 💬 **Real-time messaging** — instant delivery powered by Pusher
- 👥 **Group conversations** — create and manage group chats
- 🟢 **Online presence** — see who's active right now
- 👀 **Seen receipts** — know when your messages are read
- 🖼️ **Image sharing** — upload and send images via Cloudinary
- 🔐 **Full auth flow** — register, email verification, password reset
- 🌐 **Social login** — sign in with OAuth providers
- ⚙️ **Profile settings** — update your name and avatar
- 📱 **Responsive UI** — works across desktop and mobile

## 🛠️ Tech Stack

| Layer | Technologies |
| --- | --- |
| Framework | Next.js (App Router), React, TypeScript |
| Auth | NextAuth / Auth.js, bcrypt |
| Database | Prisma ORM |
| Real-time | Pusher |
| Media | Cloudinary |
| Email | Resend, Nodemailer |
| State | Zustand |
| UI | Tailwind CSS, Radix UI, Headless UI |

## 🚀 Getting Started

### Prerequisites

- Node.js 18+ and npm
- A database supported by Prisma
- Accounts for: Pusher, Cloudinary, Resend, and your OAuth providers

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/Keshavkumar04/xchat.git
cd xchat

# 2. Install dependencies
npm install

# 3. Set up environment variables (see below)
cp .env.example .env

# 4. Apply the database schema
npx prisma db push

# 5. Start the dev server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Environment Variables

Create a `.env` file in the project root *(confirm exact key names against the source)*:

```env
DATABASE_URL=""

# NextAuth / Auth.js
AUTH_SECRET=""
NEXTAUTH_URL="http://localhost:3000"

# OAuth providers
GITHUB_ID=""
GITHUB_SECRET=""
GOOGLE_CLIENT_ID=""
GOOGLE_CLIENT_SECRET=""

# Pusher
NEXT_PUBLIC_PUSHER_APP_KEY=""
PUSHER_APP_ID=""
PUSHER_SECRET=""

# Cloudinary
NEXT_PUBLIC_CLOUDINARY_CLOUD_NAME=""

# Email
RESEND_API_KEY=""
```

## 📜 Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Build for production |
| `npm run start` | Run the production build |
| `npm run lint` | Lint the codebase |

## 📁 Project Structure

```
xchat/
├── app/
│   ├── (auth)/         # Login, register, verification, reset
│   ├── conversations/  # Conversation list & chat threads
│   ├── dashboard/      # User directory
│   └── apicall/        # REST endpoints for chat actions
├── actions/            # Server actions (auth + data fetching)
├── components/         # auth / chat / sidebar / UI components
├── prisma/             # Database schema
└── schemas/            # Zod validation schemas
```

<div align="center">

---

Built with 💚 by [**Keshav Kumar**](https://github.com/Keshavkumar04)

</div>
