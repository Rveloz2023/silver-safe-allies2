# Silver Safe Allies — Project Summary
**Owner:** Rafael Veloz (rrveloz2019@gmail.com)  
**Date:** June 1, 2026  
**GitHub:** https://github.com/rrveloz2019-arch/Silver-safe-allies2  

---

## What Is Silver Safe Allies?

A professional device security monitoring platform that allows a business (admin) and technicians to monitor PCs, laptops, tablets, and cell phones for clients. Clients subscribe to a plan and have their devices protected.

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | Next.js 16 (App Router), TypeScript, Tailwind CSS |
| Backend / Database | Supabase (PostgreSQL + Auth + RLS) |
| Payments | Stripe (test mode) |
| Hosting (planned) | Vercel |
| Repository | GitHub |

---

## Supabase Project

- **Project ID:** `kropjucbzxccwurhslzy`
- **URL:** `https://kropjucbzxccwurhslzy.supabase.co`
- **RLS:** Enabled on all tables

---

## Database Tables

| Table | Purpose |
|-------|---------|
| `profiles` | Stores user info and role (admin/technician/client) |
| `clients` | Client records linked to profiles |
| `subscriptions` | Plan and billing info per client |
| `devices` | Devices being monitored per client |
| `alerts` | Security alerts triggered on devices |
| `scan_reports` | Security scan results per device |
| `assignments` | Links technicians to clients |

### Auto-Profile Trigger
When a user signs up via Supabase Auth, a PostgreSQL trigger automatically creates a row in `profiles`.

### RLS Policies
- **Admins** can see and manage everything
- **Technicians** can only see their assigned clients
- **Clients** can only see their own data

---

## User Roles

| Role | Access |
|------|--------|
| Admin | Full control — manage clients, technicians, devices, billing |
| Technician | View/manage assigned clients and their devices |
| Client | View own devices, alerts, subscription |

---

## Stripe Setup (Test Mode)

| Product | Price | Stripe Product ID |
|---------|-------|-------------------|
| Membership Fee (one-time) | $49 | prod_UcEeJ6H8dZX1Y5 |
| Basic Plan (1 device) | $39/mo | prod_UcEhcryigzWdEo |
| Couple Plan (2 devices) | $69/mo | prod_UcEiCWPrGjV0pD |
| Family Plan (5 devices) | $99/mo | prod_UcEkeWCjt9iOA8 |

> ⚠️ Price IDs (starting with `price_`) still need to be retrieved from Stripe dashboard to wire up checkout.

---

## Environment Variables (.env.local)

```
NEXT_PUBLIC_SUPABASE_URL=https://kropjucbzxccwurhslzy.supabase.co
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=sb_publishable_9VL-dF5SMgprX1UJpdxAvQ_y1xbAakI
SUPABASE_SECRET_KEY=sb_secret_IzloCn8SHlBEnPXdVwpZsQ_DGKr25yO
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_test_51TZi6cLpYOhdy9dEY3N0VjG3qiR2LOurR6bln52yfHOceEqPAftzOiZw7JukbYkZHNL7fJDz9jzd1xx9BWWTmg3q00xE3bHVY6
STRIPE_SECRET_KEY=sk_test_51TZi6cLpYOhdy9dEIcPaYhvZWxbdeMdqLMcbi6mkEp6lo37QevRrFUUMJ8gtBmM5X7TOYlvjmLck3sVMeT05sqs400Uwn3eNAV
```

---

## Project File Structure

```
C:\Users\rafae\Projects\silver-safe-allies\
├── src/
│   ├── app/
│   │   ├── page.tsx              ← Home page (Sign In / Get Started buttons)
│   │   ├── login/
│   │   │   └── page.tsx          ← Login form with role-based redirect
│   │   └── signup/
│   │       └── page.tsx          ← Signup form with plan selection
│   └── lib/
│       └── supabase.ts           ← Supabase client setup
├── .env.local                    ← Environment variables (NOT in GitHub)
├── package.json
└── next.config.ts
```

---

## Pages Built So Far

### 1. Home Page (`/`)
- Dark navy background
- "Silver Safe Allies" title
- "Professional Device Security Monitoring" subtitle
- **Sign In** button → `/login`
- **Get Started** button → `/signup`

### 2. Login Page (`/login`)
- Email + password form
- On success, redirects by role:
  - Admin → `/admin`
  - Technician → `/technician`
  - Client → `/client`

### 3. Signup Page (`/signup`)
- Full name, email, password fields
- Plan selector: Basic $39 / Couple $69 / Family $99
- Shows "$49 one-time membership fee" notice
- Creates account in Supabase Auth

---

## Pending Tasks

- [ ] Set admin role for your account in Supabase:
  ```sql
  UPDATE public.profiles SET role = 'admin' 
  WHERE id = '51ac7db0-f8a2-4d0c-9f1d-42633adb876e';
  ```
- [ ] Get Stripe Price IDs from dashboard
- [ ] Build Admin Dashboard (`/admin`)
- [ ] Build Client Portal (`/client`)
- [ ] Build Technician Portal (`/technician`)
- [ ] Wire up Stripe checkout for signup
- [ ] Deploy to Vercel

---

## How to Run Locally

```powershell
cd C:\Users\rafae\Projects\silver-safe-allies
npm run dev
```
Then open **http://localhost:3000** in your browser.

## How to Push to GitHub

```powershell
cd C:\Users\rafae\Projects\silver-safe-allies
git add .
git commit -m "Your message here"
git push origin master
```
