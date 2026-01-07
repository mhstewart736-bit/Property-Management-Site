# AGENTS.md

## 1. Project Overview
**Goal:** Build a modern Property Management System (PMS) for landlords and tenants.
**Core Features:**
- Public property listings with image galleries.
- Tenant portal for rent payments and maintenance requests.
- Landlord dashboard for lease management and financial reporting.
- Role-based access control (Admin/Landlord vs. Tenant).

## 2. Tech Stack & Standards
- **Framework:** Next.js (latest stable) with TypeScript. Use the App Router (`app/` directory).
- **Styling:** Tailwind CSS. Use mobile-first responsive design.
- **Database:** PostgreSQL (via Prisma ORM or Supabase).
- **Forms:** React Hook Form + Zod for validation.
- **UI Components:** Radix UI or Shadcn/ui for accessible primitives.

## 3. Coding Rules (Non-Negotiable)
- **Type Safety:** No `any` types. All database models must have corresponding TypeScript interfaces.
- **Security:** 
  - NEVER hardcode secrets (API keys, DB credentials) in code. Use `.env.local`.
  - Ensure RLS (Row Level Security) is planned for all user data.
- **Error Handling:** Wrap server actions in try/catch blocks and return standardized error objects.
- **Performance:** Use `next/image` for all property photos. Optimize for Core Web Vitals.

## 4. Architecture Guidelines
- **Server Components:** Fetch data in React Server Components (RSC) by default.
- **Client Components:** Use `'use client'` only for interactive elements (forms, buttons).
- **File Structure:**
  - `/components`: Reusable UI parts (Buttons, Cards).
  - `/lib`: Utility functions and DB clients.
  - `/app/(dashboard)`: Protected routes for logged-in users.
  - `/app/(marketing)`: Public facing pages.

## 5. Testing & Quality
- Write unit tests for all financial calculation utilities (e.g., prorated rent).
- Ensure all forms have client-side validation before submission.
