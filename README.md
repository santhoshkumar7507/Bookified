#  Bookified

> **Transform your books into interactive AI conversations.** Upload PDF books, explore a personal digital library, and chat with your literature in real time using AI voice synthesis

[![Next.js](https://img.shields.io/badge/Next.js-16.4-black?style=for-the-badge&logo=next.js)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0-blue?style=for-the-badge&logo=typescript)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-CSS%204-38B2AC?style=for-the-badge&logo=tailwind-css)](https://tailwindcss.com/)
[![Clerk](https://img.shields.io/badge/Clerk-Authentication-6C47FF?style=for-the-badge&logo=clerk)](https://clerk.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Database-47A248?style=for-the-badge&logo=mongodb)](https://www.mongodb.com/)

-----

##  Features

- **📖 Interactive AI Voice Conversations**: Chat directly with your uploaded books using real-time voice powered by Vapi AI.
- **🎙️ Customizable Voice Selection**: Choose between diverse voice profiles and styles for dynamic audio responses.
- **📝 Real-time Transcripts**: Follow live synchronized transcripts of your conversations with the book agent.
- **📑 PDF Upload & Processing**: Seamlessly upload PDF books with automated cover extraction and metadata parsing.
- **🔐 User Authentication**: Complete secure sign-in, sign-up, and session management via Clerk.
- **💳 Subscription & Billing**: Built-in support for tiered billing plans and subscription status management.
- **🔍 Book Library & Search**: Explore, browse, and search through your personalized book collection.
- **⚡ Modern Responsive UI**: Crafted with Tailwind CSS, Radix UI primitives, shadcn styling, and smooth animations.

-----

##  Tech Stack

- **Framework**: Next.js 16 (App Router & Turbopack)
- **Frontend**: React 19, TypeScript
- **Styling**: Tailwind CSS 4, Radix UI, shadcn, Sonner (Toasts), Lucide React Icons
- **AI & Voice**: Vapi AI Web SDK (`@vapi-ai/web`)
- **Authentication**: Clerk (`@clerk/nextjs`)
- **Database & ODM**: MongoDB & Mongoose
- **File Storage**: Vercel Blob (`@vercel/blob`)
- **PDF Processing**: `pdfjs-dist`


---

##  Getting Started

Follow the steps below to set up and run the Bookified application locally.

### Prerequisites

Ensure you have the following installed on your machine:
- **Node.js** (v20.x or later recommended)
- **npm**, **yarn**, or **pnpm**
- **MongoDB** instance (local or MongoDB Atlas connection URI)
- Accounts for **Clerk**, **Vapi AI**, and **Vercel Blob**

### 1. Clone the Repository

```bash
git clone https://github.com/santhoshkumar7507/Bookified.git
cd Bookified/my-app
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Environment Variables Configuration

Copy the example environment template or create a `.env.local` file inside the `my-app` directory and populate it with your API keys:

```bash
cp my-app/.env.example my-app/.env.local
```

```env
# Clerk Authentication
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_
CLERK_SECRET_KEY=sk_test_...
NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up
NEXT_PUBLIC_CLERK_BILLING_ENABLED=true

# Database (MongoDB)
MONGODB_URI=mongodb+srv://<username>:<password>@cluster0.mongodb.net/bookified?retryWrites=true&w=majority

# Vapi AI (Voice Assistant)
NEXT_PUBLIC_VAPI_API_KEY=your_vapi_public_api_key
NEXT_PUBLIC_ASSISTANT_ID=your_vapi_assistant_id

# Vercel Blob (PDF & File Storage)
BLOB_READ_WRITE_TOKEN=vercel_blob_rw_...
```

### 4. Run the Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to experience Bookified!


---

##  Project Architecture

```
Bookified/
├── .github/
│   └── workflows/
│       └── lint.yml                 # Automated CI linting & quality checks
├── my-app/
│   ├── app/
│   │   ├── (root)/                  # Main application routes & dashboard
│   │   │   ├── books/new/           # Upload new book interface
│   │   │   ├── subscriptions/       # Billing and plan tier selection
│   │   │   └── page.tsx             # Home landing & library explorer
│   │   ├── api/                     # Backend API handlers (e.g., upload, vapi search)
│   │   ├── books/[slug]/            # Book reader and interactive AI voice room
│   │   ├── sign-in/                 # Clerk sign-in page
│   │   ├── sign-up/                 # Clerk sign-up page
│   │   └── layout.tsx               # Root layout with ClerkProvider & Navbar
│   ├── components/
│   │   ├── BookCard.tsx             # Book preview card
│   │   ├── FileUploader.tsx         # Drag-and-drop PDF uploader
│   │   ├── HeroSection.tsx          # Landing hero component
│   │   ├── Navbar.tsx               # Global navigation bar
│   │   ├── Transcript.tsx           # Real-time voice conversation transcripts
│   │   ├── UploadForm.tsx           # Multi-step book creation form
│   │   ├── VapiControls.tsx         # Audio call controls (start, mute, end)
│   │   ├── VoiceSelector.tsx        # Voice persona and accent picker
│   │   └── ui/                      # Base UI design system components
│   ├── database/                    # Mongoose database models & connection
│   ├── hooks/
│   │   └── useVapi.ts               # Custom hook managing Vapi voice sessions
│   ├── lib/                         # Utility helpers, constants, and types
│   ├── public/                      # Static assets & icons
│   ├── .env.example                 # Template environment variables
│   └── package.json                 # Next.js dependencies & scripts
├── .gitignore                       # Repository ignore rules
├── CONTRIBUTING.md                  # Contribution and development guidelines
└── README.md                        # Documentation and architecture guide
```

-----

##  How It Works

1. **Upload & Parse**: Users upload a PDF book. The application extracts cover art and processes text content using `pdfjs-dist` and stores the document securely on Vercel Blob.
2. **Library Management**: Book metadata and user libraries are saved in MongoDB.
3. **Voice AI Session**: When opening a book, users initiate a voice call powered by Vapi AI. The agent assumes the persona of the book's context, answering questions and narrating key concepts in real-time.
4. **Live Transcriptions**: As conversation progresses, spoken dialogue is simultaneously rendered into readable transcripts on screen.

-----

##  Voice AI Personas & Audio Tuning

Bookified integrates **Vapi AI** with **ElevenLabs** speech synthesis models, delivering human-like, dynamic book reading and discussion.

### Available Voice Personas

| Voice | Gender | Persona & Accent | Character Profile |
| :--- | :--- | :--- | :--- |
| **Rachel** *(Default)* | Female | Young American | Calm, clear, and articulate — optimal for non-fiction and learning |
| **Sarah** | Female | Young American | Soft, approachable, and engaging — great for storytelling |
| **Dave** | Male | British-Essex | Casual, energetic, and conversational |
| **Daniel** | Male | British | Authoritative, warm, and resonant — ideal for deep analysis |
| **Chris** | Male | American | Relaxed, friendly, and easy-going |

### Voice Settings Reference

- **Stability (`0.45`)**: Balanced for natural emotional inflection without voice cracks.
- **Similarity Boost (`0.75`)**: High clarity while maintaining distinct voice identity.
- **Speed (`1.0x`)**: Natural conversational cadence.
- **Smart Turn-Taking**: Configured with 0.4s endpoint wait time, backchanneling, and background denoising to prevent awkward interruptions.

-----

##  Database Architecture & Data Models

Bookified utilizes **MongoDB** via **Mongoose** with indexed schemas designed for scalable text search and session tracking:

### 1. `Book` Model
Represents the primary book entity associated with a user:
- `clerkId` *(String, indexed)*: The owner's Clerk user ID.
- `title` & `slug` *(String, unique)*: Human-readable title and URL-friendly unique identifier.
- `author` *(String)*: Author of the work.
- `persona` *(String)*: Custom AI prompt directive/persona context for the book.
- `fileURL` & `fileBlobKey` *(String)*: Vercel Blob document endpoint and key.
- `coverURL` & `coverBlobKey` *(String)*: Book cover image endpoint and storage key.
- `fileSize` *(Number)*: Document size in bytes.
- `totalSegments` *(Number)*: Count of processed text chunks.

### 2. `BookSegment` Model
Stores processed and parsed chunks of the PDF for context retrieval:
- `bookId` *(ObjectId, ref: 'Book')*: Parent book reference.
- `content` *(String)*: The raw textual segment content *(indexed for full-text search)*.
- `segmentIndex` *(Number)*: Sequential position within the book.
- `pageNumber` *(Number, indexed)*: Corresponding page in the original PDF.
- `wordCount` *(Number)*: Token/word estimation for context sizing.

### 3. `VoiceSession` Model
Tracks AI call usage and voice minutes for billing quotas:
- `clerkId` *(String, indexed)*: Clerk user ID.
- `bookId` *(ObjectId, ref: 'Book')*: The book engaged during the call.
- `startedAt` & `endedAt` *(Date)*: Call lifecycle timestamps.
- `durationSeconds` *(Number)*: Call length used to compute subscription usage.
- `billingPeriodStart` *(Date, indexed)*: Active billing cycle start date.

-----

## 🔌 API Endpoints & Real-time Tool Calling

Bookified provides specialized backend endpoints to power secure client uploads and real-time voice retrieval:

### 1. `POST /api/upload`
Secured with Clerk authentication for direct client-to-cloud uploads via Vercel Blob:
- **Authentication**: Requires active Clerk session (`userId`).
- **Supported Formats**: `application/pdf`, `image/jpeg`, `image/png`, `image/webp`.
- **Limits**: Maximum 50MB for PDF documents, 10MB for cover images.
- **Workflow**: Generates a pre-signed client upload token with user metadata attached.

### 2. `POST /api/vapi/search-book`
Vapi AI Function Tool Call webhook for dynamic book content grounding:
- **Purpose**: Called in real time by Vapi voice assistants during an active conversation.
- **Parameters**: `bookId` (MongoDB ID) and `query` (user's spoken search intent).
- **Execution**: Queries indexed `BookSegment` models for semantic and full-text matches, returning the top relevant passages to ground the voice response accurately.
- **Health Check**: `GET /api/vapi/search-book` returns `{ status: "ok" }`.

-----

## 💳 Subscription Plans & Quota Limits

Bookified features multi-tiered subscription plans powered by Clerk Billing (or native fallback UI):

| Plan Tier | Max Books | Monthly Sessions | Session Length | Session History |
| :--- | :--- | :--- | :--- | :--- |
| **Free** | 1 Book | 5 Sessions | 5 minutes | ❌ Disabled |
| **Standard** | 10 Books | 100 Sessions | 15 minutes | ✅ Enabled |
| **Pro** | 100 Books | Unlimited | 60 minutes | ✅ Enabled |

To enable automated checkout via Clerk & Stripe, set `NEXT_PUBLIC_CLERK_BILLING_ENABLED=true` in your `.env.local` and connect your Stripe account within the [Clerk Dashboard](https://dashboard.clerk.com/~/billing/settings).

-----

## 🌐 Production Deployment

The easiest way to deploy Bookified is using the [Vercel Platform](https://vercel.com/):

1. **Push your code** to GitHub.
2. **Import the repository** into Vercel and set the Root Directory to `my-app`.
3. **Configure Environment Variables** in the Vercel Project Settings matching `.env.local`:
   - `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` & `CLERK_SECRET_KEY`
   - `MONGODB_URI`
   - `NEXT_PUBLIC_VAPI_API_KEY` & `NEXT_PUBLIC_ASSISTANT_ID`
   - `BLOB_READ_WRITE_TOKEN`
4. **Deploy**: Vercel will automatically build and deploy your Next.js application.

-----

##  Troubleshooting & FAQ

<details>
<summary><b>1. Microphone permissions blocked during Vapi voice call</b></summary>

Ensure your browser has granted microphone access permissions to `localhost:3000` or your production domain. On Chrome, verify via `Settings > Privacy & Security > Site Settings > Microphone`.
</details>

<details>
<summary><b>2. Mongoose / MongoDB connection errors</b></summary>

Ensure your MongoDB Atlas network access IP whitelist includes `0.0.0.0/0` (allow all) or your specific IP address. Also check that your connection string has proper URL encoding for special characters in the password.
</details>

<details>
<summary><b>3. Vercel Blob 401 Unauthorized on file upload</b></summary>

Verify that your `BLOB_READ_WRITE_TOKEN` is set properly in `.env.local` and that you are signed into the app with Clerk, as anonymous uploads are rejected for security.
</details>

-----

## Roadmap

- [x] PDF Book Upload with cover extraction
- [x] Real-time voice interaction with Vapi AI
- [x] Clerk authentication & subscription tiers
- [x] Synchronized speech transcription UI
- [ ] EPUB & MOBI format support
- [ ] Multi-lingual book translation and narration
- [ ] Exportable discussion summaries & study notes


-----

##  Contributing

Contributions, issues, and feature requests are welcome! Please check out the [CONTRIBUTING.md](CONTRIBUTING.md) guide for setup instructions, commit conventions, and pull request guidelines. Feel free to also visit the [issues page](https://github.com/santhoshkumar7507/Bookified/issues).

-----

##  License

This project is open-source and available under the [MIT License](LICENSE).

-----
