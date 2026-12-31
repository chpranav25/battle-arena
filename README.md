# BATTLE ARENA — FREE FIRE AUCTION

Responsive React + Tailwind auction application with a local demo mode and a Supabase-backed multiplayer mode.

## Run locally

```bash
npm install
cp .env.example .env.local
npm run dev
```

Without Supabase environment variables, the app runs in demo mode. The role selector at the bottom-right lets you preview Admin, Team owner, and Spectator. Demo data is held in browser memory and resets on refresh. This mode is for testing the interface and auction flow, not for a real multi-user tournament.

## Supabase setup

1. Create a Supabase project.
2. Open **SQL Editor** and run `supabase/schema.sql`.
3. Create users in Supabase Authentication.
4. Set the environment variables in `.env.local`:

```env
VITE_SUPABASE_URL=https://YOUR_PROJECT.supabase.co
VITE_SUPABASE_ANON_KEY=YOUR_SUPABASE_ANON_KEY
```

5. Assign roles and team ownership from SQL Editor. Replace the email addresses with the accounts you created:

```sql
update public.profiles set role='admin' where email='admin@example.com';
update public.profiles set role='owner', team_id=(select id from public.teams where name='HELLFIRE') where email='hellfire@example.com';
update public.profiles set role='owner', team_id=(select id from public.teams where name='SHADOW WOLVES') where email='shadow@example.com';
update public.profiles set role='owner', team_id=(select id from public.teams where name='GOLDEN DRAGONS') where email='golden@example.com';
update public.profiles set role='owner', team_id=(select id from public.teams where name='NIGHT RAIDERS') where email='night@example.com';
update public.profiles set role='owner', team_id=(select id from public.teams where name='VENOM STRIKERS') where email='venom@example.com';
```

6. In Supabase **Database → Publications**, ensure `supabase_realtime` includes `bids`, `teams`, `players`, `squad_purchases`, `auction_settings`, `auction_history`, and `device_registrations`. The app subscribes to database changes and refreshes the snapshot.
7. Deploy the Vite app to Vercel, Netlify, or another static hosting provider and set the same environment variables there.

## Auction rules

- Five teams, ₹50,00,000 virtual budget each; four-player squad cap.
- Base price is rating × ₹1,00,000; bid increment ₹50,000.
- Each final squad must have exactly one 5-star player and at least one 2-star player.
- A bid is rejected if it would leave too few slots to satisfy the required star composition.
- Supabase `place_bid` and `admin_auction_action` are `SECURITY DEFINER` RPCs with server-side role, team, player, budget, squad-size, opening-bid, increment and composition validation.
- Device registration caps are five approved team devices per team and 20 approved spectator devices overall. Admin approval/removal is server-side.

## Security notes before a public tournament

- Never expose a Supabase `service_role` key in the browser. Use only the anon/publishable key.
- Keep role assignment restricted to a trusted project owner. The included SQL comments show role assignment from SQL Editor; do not create a public role-edit endpoint.
- Configure Supabase Auth email/password policies, email confirmation, rate limits and CAPTCHA as appropriate.
- Add a trusted server/Edge Function to bind a device registration to a durable device fingerprint if strict device identity is required. Browser-provided device names are labels, not tamper-proof hardware identity.
- Enable and verify Realtime publication for the listed tables. The client refreshes the snapshot on database events.
- The SQL migration is intended for a fresh Supabase project. Review it against your existing schema before applying to a project with existing tables.

## Files

- `src/App.jsx` — responsive auction UI, demo interactions, auth, realtime subscription, role-aware controls.
- `src/data.js` — canonical 20-player pool and local auction rule checks.
- `src/backend.js` — Supabase client initialization.
- `supabase/schema.sql` — database, seed data, RLS, secure bidding/admin/device RPCs.
