# Nightly Reads

A polished, responsive dark-academia book library with a built-in reader, account flows, membership selection, and local payment review submissions.

## Run locally

Open `index.html` directly, or serve the repository:

```bash
python3 -m http.server 4173
```

Then visit `http://localhost:4173`.

## Data

The demo uses browser `localStorage` for accounts, unlocked books, bookmarks, and payment submissions. It is ready to connect to a backend or replace with Supabase for persistent cross-device accounts and approvals.
