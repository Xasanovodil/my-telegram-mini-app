# Family Remittance — Telegram app

A coordination platform for a company that helps people working abroad send money
to their families. Workers create accounts, send money (which the company receives
in cash), and the family collects the cash in person after the admin verifies a
**pickup code** against the recipient's **ID code**. Delivered as a **Telegram bot +
Mini App**, with a separate web **Admin Dashboard**.

> The app does **not** move real money — it generates/verifies codes, notifies
> people, keeps 12 months of history, handles referrals, and provides admin↔user
> chat. Cash is handled offline by the company. Running a real remittance service
> is regulated (licensing, KYC/AML); handle that before going live.

## What's inside (monorepo)

| Package    | What it is                                                        |
| ---------- | ----------------------------------------------------------------- |
| `shared`   | Zod schemas + shared TypeScript types used by every app           |
| `server`   | Express REST API + grammY bot + Socket.IO chat + Prisma/Postgres  |
| `miniapp`  | React (Vite) Telegram Mini App for users                          |
| `admin`    | React (Vite) Admin Dashboard for company staff                    |

## Features

- **Login + password** per account (the "key" that unlocks the app), persistent across logout/login. Each user gets a permanent **ID code**.
- **Send money** by recipient ID code or saved contact, with an optional note → a unique **pickup code** is generated and the recipient is notified (bot push + in-app).
- **Admin payout verification**: enter pickup code + ID code → the system confirms they match an unpaid transfer → mark paid out (audit-logged).
- **History**: 12-month line graph (sent vs received) + detailed list with notes.
- **Contacts**: save people by ID code with nicknames ("dad", "son").
- **Referrals**: `t.me/<bot>?start=ref_<idCode>` deep links; inviter earns **$10** once the invitee makes their first transfer.
- **Support chat**: real-time admin↔user chat (Socket.IO) with offline Telegram pings.

## Prerequisites

- Node.js 20+ (tested on 24)
- A PostgreSQL database. Either install Postgres locally, or use a free hosted one
  (Neon, Supabase, Railway). Put the connection string in `server/.env`.
- A Telegram bot token from [@BotFather](https://t.me/BotFather) (for the bot +
  Mini App; optional for pure browser/API testing).

## Setup

```bash
# 1. Install all workspaces
npm install

# 2. Configure the server
cp server/.env.example server/.env
#   then edit server/.env and set at least DATABASE_URL (and JWT_SECRET)

# 3. Build shared types (other packages import its compiled output)
npm run build:shared

# 4. Create the database schema + seed demo data
npm run prisma:generate
npm run prisma:migrate        # creates tables (needs a reachable DATABASE_URL)
npm run prisma:seed           # admin/admin123 + two demo users
```

The seed prints the demo accounts, e.g.:

```
admin / admin123
ahmad / password123   idCode=ID-XXXXXXXX
fatima / password123  idCode=ID-YYYYYYYY
```

## Run (development)

In separate terminals:

```bash
npm run dev:server     # API + bot + sockets on http://localhost:4000
npm run dev:miniapp    # Mini App on http://localhost:5173
npm run dev:admin      # Admin Dashboard on http://localhost:5174
```

- **Admin Dashboard**: open http://localhost:5174 and sign in with `admin / admin123`.
- **Mini App in a browser** (no Telegram): open http://localhost:5173. With
  `ALLOW_INSECURE_AUTH=true` in `server/.env` you can register/log in without a
  Telegram session (for development only).

### Testing inside Telegram

1. Set `TELEGRAM_BOT_TOKEN` and `TELEGRAM_BOT_USERNAME` in `server/.env`.
2. Expose the Mini App over HTTPS (Telegram requires it):
   ```bash
   npx cloudflared tunnel --url http://localhost:5173
   ```
   Put the resulting HTTPS URL in `MINIAPP_URL` (and add it to `CORS_ORIGINS`).
   Point the Mini App's `VITE_API_URL` at a tunnel for the API too if testing on a phone.
3. In @BotFather, set the Mini App / menu button URL to your `MINIAPP_URL`.
4. Open the bot, tap **Open app**, register, and try the flows below.

## End-to-end flow to try

1. As **ahmad**, log in and **send** money to **fatima**'s ID code with a note.
2. **fatima** receives a notification with a **pickup code** (Inbox tab + bot message).
3. In the **Admin Dashboard → Verify payout**, enter fatima's pickup code + her ID
   code → it approves and marks the transfer **paid out**; both users are notified.
4. Check **History** for both users — the line graph reflects the amounts; **View
   details** shows the transfer with its note.
5. Try **Referrals** (copy invite link), **Contacts** (save "dad"/"son"), and
   **Support chat** (message between user and admin).

## Tests

```bash
npm test     # Vitest: code generation, initData HMAC, payout rule, history bucketing
```

## Production notes

- Set `ALLOW_INSECURE_AUTH=false` so Telegram `initData` is always validated.
- Set a strong `JWT_SECRET`, lock `CORS_ORIGINS` to your real domains.
- Run `npm run build` then `npm start --workspace server`; serve the built
  `miniapp/dist` and `admin/dist` as static sites over HTTPS.
- Use `prisma migrate deploy` against the production database.
