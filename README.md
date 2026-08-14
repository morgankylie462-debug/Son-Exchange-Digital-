# SON EXCHANGE DIGITAL — GitHub-ready starter

Stack: Next.js + TypeScript + Supabase Postgres/Auth + Paystack.

Business rules:
- 15% platform commission / 85% seller share
- 7-day seller trial
- Manual seller approval after KYC and voice-call meeting
- Seller wallet ledger in NGN kobo
- Minimum withdrawal ₦5,000
- Maximum withdrawal ₦100,000 per request
- Withdrawal window Monday-Friday, 09:00-18:00 Africa/Lagos
- ₦2,000 referral reward after a qualifying action

Setup:
1. Create a Supabase project.
2. Run `supabase/schema.sql` in Supabase SQL Editor.
3. Copy `.env.example` to `.env.local`.
4. Add Supabase and Paystack TEST credentials.
5. Run `npm install`.
6. Run `npm run dev`.

Never commit secret keys. GitHub Pages cannot safely run this backend; use a server-capable host such as Vercel for the dynamic app.

Before real money:
- complete Supabase RLS policies and admin authorization;
- integrate approved KYC provider; do not store raw NIN unnecessarily;
- create Paystack seller subaccounts only after seller approval;
- implement signed, idempotent payment webhooks;
- implement provider payout/transfer worker;
- implement refunds/disputes/fraud controls;
- complete applicable Nigerian legal/compliance review.
