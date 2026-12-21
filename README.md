# OLAQ Concept Technology

Premium responsive agency website built with HTML, CSS, JavaScript and Vercel serverless API routes.

## Deploy
Import this repository into Vercel with the project root set to the repository root. No build command is required.

## Supabase setup
1. Create a Supabase project for this website.
2. Run `supabase-schema.sql` in its SQL Editor.
3. Add Vercel environment variables: `SUPABASE_URL`, `SUPABASE_ANON_KEY`, and `SUPABASE_SERVICE_ROLE_KEY`.
4. Enable Supabase email/password Auth. Create your admin user and assign `app_metadata.role = admin` using a trusted server-side admin process. Do not put the service role key in frontend code.

## eBook payments
The eBook page is intentionally in preview mode. Before collecting money, set a confirmed price, configure Paystack test/live keys, create a private Supabase Storage bucket for the eBook, and implement payment-record-backed access/download verification. The current initialize endpoint intentionally refuses to take payment until that complete flow is configured. Never expose the Paystack secret key or Supabase service role key in public files.

## Contact
Project enquiries are stored in the Supabase `enquiries` table through `/api/contact`. Until the environment variables and schema are configured, the form reports that the inbox is unavailable.

## Featured project
OLAQ Verify SMS: https://olaq-verify-sms-theta.vercel.app/