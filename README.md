# Freddy's POS — deploy tree

Point of sale for Freddy's Seafood Grill & Restaurant, Pagsanjan, Laguna.

This repo is exactly what Vercel serves: plain HTML, CSS and JavaScript with no
framework and no build step, talking to Supabase over PostgREST.

- **Live:** https://freddysresto.vercel.app
- **Public menu board:** https://freddysresto.vercel.app/board.html
- **Build:** 33

## Importing this to Vercel

1. Create a new GitHub repository and upload these files to it.
2. In Vercel, **Add New → Project**, and import that repository.
3. Framework preset **Other**. Leave the build command empty and the output
   directory as the root. `vercel.json` already pins all of this.
4. Deploy.

There is nothing to configure and no environment variables to set. The Supabase
project URL and publishable key are in `supabase-config.js` and are meant to be
public — see below.

## Is it safe that the key is in the repo?

Yes. `supabase-config.js` holds the **publishable** key, which tells the
browser which project to talk to and grants nothing on its own. Every table it
can reach is behind row level security, and every write worth guarding goes
through a `SECURITY DEFINER` function in the database that checks who is
calling and recomputes the numbers itself.

A **service_role** key would be a different matter entirely and must never
appear here.

## What is not in this repo

The 25 database migrations, the flattened `deploy-schema.sql`, the CI checks
and the full documentation live in the **full project archive**, not here. This
tree is deploy-only, which is why it is small enough to drag into GitHub in one
go.

That split has a cost worth knowing: **this repo alone cannot rebuild the
database.** Keep the full archive somewhere durable, and treat it as the source
of truth. If you would rather not maintain two things, copy the `supabase/`
folder and `scripts/` from the full archive into this repo — `.vercelignore`
already keeps non-served files out of the deployment.

## After every upload

Drag-uploading to GitHub half-lands: new files appear while changed files stay
stale. Once Vercel goes green, open the site and check the console — it prints
`Freddy's POS — build 33`. If that is not the build you just shipped, re-upload
the files that changed and hard-refresh.

## Files

```
index.html          New order — the till
menu.html           Menu manager
inventory.html      How much of each dish has been ordered
sales.html          Sales log, date range, export, void
staff.html          Staff accounts, approval, admin rights, void PINs
settings.html       Shop details, VAT, backups
account.html        The signed-in person's own account
board.html          Public menu board — the only page meant to be indexed
login.html          Sign in and sign up

app.js              The application
board.js            The public board
freddys.css         Styling
supabase-config.js  Project URL and publishable key

vercel.json         Headers, caching, build settings
_headers            The same headers for Netlify or Cloudflare
netlify.toml        Netlify equivalent — ignored by Vercel
robots.txt          Keeps the till out of search results
```

`_headers` and `netlify.toml` are listed in `.vercelignore` and are kept only
so moving host does not quietly change the security headers.
