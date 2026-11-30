# dotsure Vet Rep Dashboard (live)

Single-file dashboard (`index.html`) hosted on Vercel, signed in per person via Supabase Auth,
sharing live leads / sales / targets / payment status through the `dotsure-pet-dashboard` Supabase project
(tables `vet_leads`, `vet_sales`, `vet_settings`).

- Only month, date, practice, agent, status and lead/policy number are stored. No customer names, emails or phone numbers.
- Frozen history (Jan–Sep 2026) is baked into `index.html`; live months sync through Supabase.
- Accounts are created by an admin in Supabase (Authentication > Users). There is no self sign-up screen.
