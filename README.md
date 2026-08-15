# GenWeb.ai

GenWeb.ai is a full-stack AI-powered website builder. Users describe the website they want in plain English, an LLM generates a complete, responsive, single-file website, and users can then iteratively refine it through a chat-based live editor before deploying it to a public shareable URL — all backed by a credit-based billing system powered by Stripe.

## ✨ Features

- **Google Sign-In** — quick authentication via Firebase, backed by a self-managed JWT session
- **AI Website Generation** — describe a site in plain English and get a complete, responsive HTML/CSS/JS website in seconds
- **Live Chat Editor** — refine your site by chatting with the AI; see changes rendered instantly in a live preview
- **Code View** — inspect and browse the generated code in a full Monaco (VS Code) editor
- **One-Click Deploy** — publish your site to a unique, public, shareable URL
- **Credit-Based Billing** — pay-as-you-go credits via Stripe Checkout, with secure webhook-verified crediting
- **Dashboard** — manage all your generated websites in one place

## 🧱 Tech Stack

### Frontend (`/client`)
- React 19 + Vite
- React Router v7
- Redux Toolkit
- Tailwind CSS v4
- Framer Motion
- Monaco Editor
- Axios
- Firebase (Google Auth only)

### Backend (`/server`)
- Node.js + Express 5
- MongoDB + Mongoose
- JWT (httpOnly cookie sessions)
- Stripe
- OpenRouter (LLM gateway) → DeepSeek model

## 📂 Project Structure

```
aibuildingwebsite/
├── client/                 # React frontend
│   └── src/
│       ├── components/     # LoginModal, shared UI components
│       ├── hooks/          # useGetCurrentUser
│       ├── pages/          # Home, Dashboard, Generate, Editor, LiveSite, Pricing
│       ├── redux/          # store.js, userSlice.js
│       ├── firebase.js     # Firebase Google Auth config
│       └── App.jsx
│
└── server/                 # Express backend
    ├── config/             # DB connection, Stripe plans
    ├── controllers/        # Route business logic
    ├── middlewares/        # isAuth (JWT verification)
    ├── models/             # user.model.js, website.model.js
    ├── routes/              # auth, user, website, billing routes
    ├── utils/               # AI generation helper, JSON extraction
    └── index.js
```

## ⚙️ How It Works

1. **Sign in** with Google — Firebase handles the popup; the backend issues its own JWT stored in an httpOnly cookie.
2. **Describe a website** on the Generate page — the prompt is checked against the user's credit balance.
3. **AI generates the site** — the prompt is wrapped in a structured system prompt and sent to an LLM via OpenRouter. The response is parsed as strict JSON (`{ message, code }`), with an automatic retry if parsing fails.
4. **Refine in the live editor** — a chat interface next to a live iframe preview. Each change request resends the full current HTML plus the new instruction, and the AI returns a complete updated file.
5. **Deploy** — a unique slug is generated, and the site becomes publicly viewable at `/site/:slug` with no login required.
6. **Buy more credits** anytime via Stripe Checkout — credits are granted only after a signature-verified webhook confirms payment.

## 🚀 Getting Started

### Prerequisites
- Node.js (v18+)
- MongoDB instance (local or Atlas)
- Firebase project (Google Auth enabled)
- Stripe account
- OpenRouter API key

### 1. Clone the repository
```bash
git clone <repo-url>
cd aibuildingwebsite
```

### 2. Backend setup
```bash
cd server
npm install
```

Create a `.env` file in `/server`:
```env
PORT=8000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
STRIPE_SECRET_KEY=your_stripe_secret_key
STRIPE_WEBHOOK_SECRET=your_stripe_webhook_signing_secret
OPENROUTER_API_KEY=your_openrouter_api_key
CLIENT_URL=http://localhost:5173
```

Run the server:
```bash
npm run dev
```

### 3. Frontend setup
```bash
cd client
npm install
```

Create a `.env` file in `/client` with your Firebase config:
```env
VITE_FIREBASE_API_KEY=...
VITE_FIREBASE_AUTH_DOMAIN=...
VITE_FIREBASE_PROJECT_ID=...
VITE_FIREBASE_APP_ID=...
VITE_API_URL=http://localhost:8000
```

Run the client:
```bash
npm run dev
```

The app will be available at `http://localhost:5173`.

## 🔐 Authentication

Google Sign-In is handled by Firebase on the client purely to retrieve the user's profile (name, email, photo). That profile is sent to the backend, which creates/finds the user in MongoDB and issues its own JWT in an httpOnly, sameSite=strict cookie — decoupling session management from the identity provider.

## 💳 Billing

Credits are purchased through Stripe Checkout (one-time payments). Credits are only added to a user's account after Stripe's `checkout.session.completed` webhook is received and its signature is verified — never based on the client-side success redirect alone.

## 📌 Known Limitations

- No automated test suite (manual testing only)
- "Deployment" serves HTML dynamically from MongoDB rather than true static hosting/CDN
- No diff-based editing — every update resends and regenerates the full HTML file
- No version history — only the latest generated code is stored per website
- No rate-limiting beyond the credit system

## 🗺️ Roadmap Ideas

- Native structured-output / JSON-mode enforcement for AI responses
- Diff-based incremental edits instead of full-file regeneration
- Real static-site hosting for deployed sites
- Version history for generated websites
- Automated test coverage

## 📄 License

This project is for educational/portfolio purposes.
