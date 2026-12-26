# MiraPlay starter

A mobile-friendly Next.js + Supabase starter for MiraPlay.

## Setup
1. Create a Supabase project.
2. In Supabase SQL Editor, run `supabase/schema.sql`.
3. In Supabase Project Settings > API, copy the Project URL and anon/public key.
4. Copy `.env.example` to `.env.local` and fill in those two values.
5. Install dependencies with `npm install`, then run `npm run dev`.
6. Push this folder to your GitHub repository, then import that repository into Vercel.
7. In Vercel Project Settings > Environment Variables, add the same two Supabase values and redeploy.

## Important
- Never put the Supabase `service_role` key in browser code, GitHub, or Vercel public variables.
- Videos are submitted as `pending`; an administrator must review and publish them.
- Wallet balances and earnings are read-only to normal users. Do not manually trust browser-side earnings.
- The 70/30 split is a displayed business rule only in this starter. Actual credited earnings must be calculated server-side after real revenue is received and verified.
- Withdrawal requests are requests only. MTN MoMo/Airtel payouts require an approved payment integration and reconciliation process; this starter does not send money.
- Before public launch, add admin moderation, fraud prevention, terms/privacy pages, and production payment processing.
