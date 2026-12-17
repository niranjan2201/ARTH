# ARTH — Stock Market App

ARTH is a modern, AI-powered stock market tracking and insights platform built with **Next.js 15**, **TypeScript**, **Tailwind CSS**, **Better Auth**, **MongoDB**, **Finnhub**, **TradingView Widgets**, and **Inngest**.

---

## Features

- **Market Dashboard**: Track real-time market overview, stock heatmaps, top stories, and market quotes powered by interactive TradingView widgets.
- **Stock Search**: Fast command-palette search (`Cmd/Ctrl + K`) to discover stocks across exchanges using the Finnhub API.
- **Stock Details & Charts**: Dedicated stock pages (`/stocks/[symbol]`) featuring interactive candlestick/baseline charts, technical analysis, company profile, and financials.
- **Personal Watchlist**: Add or remove stocks from a personal watchlist persisted in MongoDB (`/watchlist`), complete with a watchlist table and curated market news.
- **Authentication**: Secure email/password sign-up and sign-in powered by **Better Auth** with MongoDB session management and route protection middleware.
- **Automated Workflows & AI Digests**: Event-driven background jobs powered by **Inngest** and **Nodemailer** for welcome emails and AI-generated daily news digests using **Gemini**.

---

## Tech Stack

- **Framework**: [Next.js 15](https://nextjs.org/) (App Router + Turbopack), [React 19](https://react.dev/), [TypeScript](https://www.typescriptlang.org/)
- **Styling & UI**: [Tailwind CSS v4](https://tailwindcss.com/), [shadcn/ui](https://ui.shadcn.com/), [Radix UI](https://www.radix-ui.com/), [Lucide Icons](https://lucide.dev/), [Sonner](https://sonner.emilkowal.ski/)
- **Authentication**: [Better Auth](https://www.better-auth.com/)
- **Database**: [MongoDB](https://www.mongodb.com/) & [Mongoose](https://mongoosejs.com/)
- **Market Data & Charts**: [Finnhub API](https://finnhub.io/) & [TradingView Widgets](https://www.tradingview.com/widget/)
- **Background Jobs & Email**: [Inngest](https://www.inngest.com/) & [Nodemailer](https://nodemailer.com/)

---

## Project Structure

```text
ARTH/
├── README.md
└── stocks-app-main/
    ├── app/                  # Next.js App Router pages ((auth), (root), api/inngest)
    ├── components/           # UI components (Header, SearchCommand, Watchlist, TradingViewWidget, ui/)
    ├── database/             # Mongoose connection & Watchlist model
    ├── hooks/                # Custom React hooks (useDebounce, useTradingViewWidget)
    ├── lib/                  # Server actions, Better Auth config, Inngest functions, Nodemailer, constants
    ├── middleware/           # Route protection middleware
    ├── public/               # Static assets (icons, images)
    ├── scripts/              # Database connection test scripts
    └── types/                # Global TypeScript declarations
```

---

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v18+ recommended)
- [npm](https://www.npmjs.com/)
- A [MongoDB](https://www.mongodb.com/) database URI
- A [Finnhub](https://finnhub.io/) API key
- A [Google Gemini](https://aistudio.google.com/) API key (for Inngest AI workflows)

### 1. Clone the Repository

```bash
git clone https://github.com/niranjan2201/ARTH.git
cd ARTH/stocks-app-main
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Configure Environment Variables

Create a `.env` file inside `stocks-app-main/` with the following variables:

```env
NODE_ENV=development
NEXT_PUBLIC_BASE_URL=http://localhost:3000

# Finnhub
NEXT_PUBLIC_FINNHUB_API_KEY=
FINNHUB_BASE_URL=https://finnhub.io/api/v1

# MongoDB
MONGODB_URI=

# Better Auth
BETTER_AUTH_SECRET=
BETTER_AUTH_URL=http://localhost:3000

# Gemini AI
GEMINI_API_KEY=

# Nodemailer (SMTP)
NODEMAILER_EMAIL=
NODEMAILER_PASSWORD=
```

### 4. Run the Development Server

Start the Next.js app:

```bash
npm run dev
```

In a separate terminal, start the Inngest dev server for background jobs and email workflows:

```bash
npx inngest-cli@latest dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## Available Scripts

Run these commands from `stocks-app-main/`:

- `npm run dev` — Start the Next.js development server with Turbopack
- `npm run build` — Build the production bundle
- `npm run start` — Start the production server
- `npm run lint` — Run ESLint
- `npm run test:db` — Test the MongoDB connection
