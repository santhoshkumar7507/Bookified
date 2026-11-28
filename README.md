# 📚 Bookified

> **Transform your books into interactive AI conversations.** Upload PDF books, explore a personal digital library, and chat with your literature in real time using AI voice synthesis.

[![Next.js](https://img.shields.io/badge/Next.js-16.4-black?style=for-the-badge&logo=next.js)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0-blue?style=for-the-badge&logo=typescript)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-CSS%204-38B2AC?style=for-the-badge&logo=tailwind-css)](https://tailwindcss.com/)
[![Clerk](https://img.shields.io/badge/Clerk-Authentication-6C47FF?style=for-the-badge&logo=clerk)](https://clerk.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Database-47A248?style=for-the-badge&logo=mongodb)](https://www.mongodb.com/)

---

## ✨ Features

- **📖 Interactive AI Voice Conversations**: Chat directly with your uploaded books using real-time voice powered by Vapi AI.
- **🎙️ Customizable Voice Selection**: Choose between diverse voice profiles and styles for dynamic audio responses.
- **📝 Real-time Transcripts**: Follow live synchronized transcripts of your conversations with the book agent.
- **📑 PDF Upload & Processing**: Seamlessly upload PDF books with automated cover extraction and metadata parsing.
- **🔐 User Authentication**: Complete secure sign-in, sign-up, and session management via Clerk.
- **💳 Subscription & Billing**: Built-in support for tiered billing plans and subscription status management.
- **🔍 Book Library & Search**: Explore, browse, and search through your personalized book collection.
- **⚡ Modern Responsive UI**: Crafted with Tailwind CSS, Radix UI primitives, shadcn styling, and smooth animations.

---

## 🛠️ Tech Stack

- **Framework**: Next.js 16 (App Router & Turbopack)
- **Frontend**: React 19, TypeScript
- **Styling**: Tailwind CSS 4, Radix UI, shadcn, Sonner (Toasts), Lucide React Icons
- **AI & Voice**: Vapi AI Web SDK (`@vapi-ai/web`)
- **Authentication**: Clerk (`@clerk/nextjs`)
- **Database & ODM**: MongoDB & Mongoose
- **File Storage**: Vercel Blob (`@vercel/blob`)
- **PDF Processing**: `pdfjs-dist`


---

## 🚀 Getting Started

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

Create a `.env.local` file inside the `my-app` directory and populate it with your API keys:

```env
# Clerk Authentication
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_...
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
