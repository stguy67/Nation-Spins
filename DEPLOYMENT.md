# Nation Spinner deployment notes

## GitHub safety
- The original `.env` file has been excluded from this prepared archive.
- `.gitignore` ignores `.env` and other env files, while allowing `.env.example`.
- Copy `.env.example` to `.env` for local development and fill in your Supabase values.
- Do not commit service-role or other private Supabase secrets.

## Vercel
1. Import this repository into Vercel after pushing it to GitHub.
2. Set the environment variables required by the app (see `.env.example`) in the Vercel Project Settings.
3. Confirm the build command and output/adapter for the TanStack Start + Nitro configuration. The current Vite wrapper comments indicate Cloudflare as its default Nitro target; this archive does not force an unverified Vercel preset.
4. Deploy to Preview first and test local draft, room creation/joining, and multiplayer before promoting to Production.
