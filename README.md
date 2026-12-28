# one more sentence.

A minimalist public story document prototype.

## Files
- `index.html` — public-facing document and writing interaction preview.
- `config.js` — Supabase browser connection settings.

## Configure Supabase
Open `config.js` and replace:
- `https://YOUR_PROJECT_REF.supabase.co` with your Supabase **Project URL** (not the dashboard URL).
- `PASTE_YOUR_SB_PUBLISHABLE_KEY_HERE` with your Supabase publishable key.

The project reference from the dashboard URL provided is `lcqoeasgkfekorfroxdp`, so the standard project URL is:
`https://lcqoeasgkfekorfroxdp.supabase.co`

## Important current limitations
This is an early frontend prototype. It can read public story rows and project settings from Supabase, render the continuous document, display counts, and preview the sentence/payment flow.

It does NOT yet:
- create or verify PayPal payments;
- publish a contribution;
- securely enforce the one-year closing date on the server;
- implement automated personal-information / unlawful-content safeguards;
- implement a verified moderation/takedown workflow.

Do not enable public insert/update/delete permissions on the contributions table. The eventual backend must verify PayPal payment notifications and enforce the deadline before inserting a contribution.

## Deploy
This is a static site. It can be deployed with GitHub Pages or Vercel. For a beginner-friendly workflow, connect the repository to Vercel and deploy the project with no build command and `./` as the output directory.
