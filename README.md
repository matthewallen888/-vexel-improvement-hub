# Vexel Improvement Hub

Internal app for logging operational service issues that aren't NCR-worthy — miss-deliveries, packing errors, paperwork mistakes, customer comments. The goal is **visibility and trends** so we can spot patterns and improve. Sister app to the Sales Hub.

- Anyone with a `@vexel.com.au` email can sign up
- Anyone can log and comment on issues
- Managers can close, delete, and manage the third-party list
- Issues that turn out serious get **escalated to NCR** (reference is recorded; the NCR Hub stays the source of truth for formal non-conformances)

---

## Stack

- React (CRA) + react-router-dom
- Supabase (shared with Sales Hub — project `ublolsyrtbzbfkxklpfh`)
- Recharts (Trends page)
- Vercel hosting

All tables prefixed `issues_*` to coexist with Sales Hub. RLS disabled (mirrors Sales Hub).

---

## First-time setup (one go, ~15 min)

### 1. Create the GitHub repo

1. Go to https://github.com/new
2. Name: `vexel-improvement-hub`
3. Private repo
4. Don't initialise with anything (no README, no gitignore)
5. Create it

### 2. Upload these files

In the new empty repo, click **"uploading an existing file"** and drag every file from this ZIP into it. Commit to `main`.

### 3. Run the Supabase schema

1. Open the Supabase dashboard for project `ublolsyrtbzbfkxklpfh`
2. Go to **SQL Editor** → **New query**
3. Paste the entire contents of `supabase/schema.sql`
4. Run it
5. You should see new tables: `issues_profiles`, `issues_third_parties`, `issues`, `issues_comments`

### 4. Create the Vercel project

1. Go to https://vercel.com/new
2. Import the GitHub repo you just created
3. Framework preset: **Create React App** (should auto-detect)
4. **Environment variables** — add these two before deploying:
   - `REACT_APP_SUPABASE_URL` = `https://ublolsyrtbzbfkxklpfh.supabase.co`
   - `REACT_APP_SUPABASE_ANON_KEY` = (grab from Supabase → Project Settings → API → Project API keys → `anon` `public`)
5. Deploy

Once it builds, your URL will be `vexel-improvement-hub.vercel.app` (or whatever you name the Vercel project).

### 5. Sign up + promote yourself to manager

1. Open the deployed URL
2. Click "Create an account", use your `@vexel.com.au` email
3. **If Supabase has email confirmation ON**, confirm via the link in your inbox first
4. Back in Supabase SQL editor, run:

```sql
update public.issues_profiles
set is_manager = true
where email = 'matthew@vexel.com.au';  -- your real email
```

5. Sign out and back in. You should now see "Manager" badge and the "Third Parties" admin link.

### 6. Seed third parties

Go to **Third Parties** in the app and add your real freight cos, 3PLs, and suppliers. The schema seeded a few placeholders — edit or delete them.

### 7. Tell the team

Send everyone the URL. They sign up with their Vexel email, you sign them off as non-managers (default), done.

---

## Optional: Supabase email confirmation

**Recommended off** for low-friction signup. To check:

- Supabase → Authentication → Providers → Email
- Disable "Confirm email" if you want users in instantly
- The DB trigger still enforces `@vexel.com.au` either way

---

## Promoting someone else to manager later

```sql
update public.issues_profiles set is_manager = true where email = 'name@vexel.com.au';
```

Or to demote:

```sql
update public.issues_profiles set is_manager = false where email = 'name@vexel.com.au';
```

---

## File map

```
vexel-improvement-hub/
├── package.json
├── vercel.json                 SPA rewrite (so React Router works on refresh)
├── .env.example                env var names for reference
├── .gitignore
├── README.md
├── public/
│   ├── index.html
│   └── manifest.json
├── src/
│   ├── index.js                React entrypoint
│   ├── App.js                  Routes
│   ├── lib/
│   │   ├── supabase.js         Supabase client
│   │   ├── AuthContext.js      Session + profile + is_manager
│   │   ├── constants.js        Categories, statuses, severities
│   │   └── utils.js            DD/MM/YYYY date helpers
│   ├── components/
│   │   ├── Layout.js           Top nav + sign-out
│   │   ├── ProtectedRoute.js   Auth + Manager guards
│   │   ├── Modal.js            Backdrop-click-safe modal (Sales Hub pattern)
│   │   └── StatusBadge.js      Status / severity / cause badges
│   ├── pages/
│   │   ├── Login.js
│   │   ├── Signup.js           @vexel.com.au domain check
│   │   ├── Dashboard.js        List + filters + summary cards
│   │   ├── NewIssue.js         Log form
│   │   ├── IssueDetail.js      Full-page, activity feed, modal actions
│   │   ├── Trends.js           Charts + repeat-offender tables
│   │   └── ThirdParties.js     Manager-only CRUD
│   └── styles/
│       └── theme.css           All styling (Vexel brand)
└── supabase/
    └── schema.sql              Paste into SQL editor — entire DB setup
```

---

## Editing categories later

Open `src/lib/constants.js` and edit the `CATEGORIES` array. Each entry has:

```js
{
  key: 'unique_key',
  label: 'Display Label',
  defaultCause: 'internal' | 'external',
  subcategories: ['List', 'Of', 'Subcategories']
}
```

The DB just stores the strings, so adding new categories is a code-only change.

---

## Issue numbering

Issues are auto-numbered `IMP-0001`, `IMP-0002`, etc. (Improvement) via a Postgres sequence + trigger. The prefix is set in `supabase/schema.sql` inside `issues_set_issue_number()` — change the string there if you want a different prefix later.

---

## Known boundaries (matching Sales Hub conventions)

- **RLS disabled** on all `issues_*` tables (internal-only app, all access controlled at app layer)
- **Anon key in built JS** (same as Sales Hub — flagged as deferred risk)
- **No email notifications** in v1 — add later if needed (mirror `vmi-notify` pattern with an `improvement-notify` Edge Function)

---

## What's deliberately NOT in v1

These were discussed and parked:

- Email-to-ticket capture (decided: skip until forwarding behaviour emerges)
- File attachments (no need flagged yet — add when someone asks)
- Direct link to NCR Hub (separate system — only the reference number is stored)
- Customer master integration (Sales Hub quotes have messy customer strings; not worth the cross-app coupling for v1)
- Email/Slack notifications on assign/resolve (can add via Edge Function later)
