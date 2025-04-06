# Money Mind AI Setup  
*Dhruv Patel edited this page on Apr 5, 2025 · 1 revision*

---

## 🔧 Getting Started with Money Mind AI on Render with Clerk Authentication

This guide walks you through setting up **Clerk authentication**, webhook integration, and deploying **Money Mind AI** (built using Next.js and TypeScript) on [Render.com](https://render.com).

---

## 🚀 Step 1: Create a Clerk Account

1. Visit [https://clerk.com](https://clerk.com).
2. Sign up or log in to your Clerk dashboard.
3. Create a new **application** for Money Mind AI.
4. Copy your **Publishable Key** and **Secret Key** from the app settings.

---

## ⚙️ Step 2: Integrate Clerk in Your Next.js App

Install Clerk’s Next.js package:

```bash
npm install @clerk/nextjs







Create a .env.local file in your project root and add the following:

env
Copy
Edit
```bash
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=your_publishable_key
CLERK_SECRET_KEY=your_secret_key
Create a middleware file at src/middleware.ts:

ts
Copy
Edit
import { authMiddleware } from "@clerk/nextjs";

export default authMiddleware();

export const config = {
  matcher: ["/((?!.*\\..*|_next).*)", "/", "/(api|trpc)(.*)"],
};



