READ THIS BEFORE YOU PUSH THIS REPO.

Everything in this zip is text (.html, .js, .css, .json, .toml, .txt, .xml,
.gitignore) — reconstructed from the project files and chat history in this
conversation. That is everything Claude has access to.

What is NOT in this zip, because it is binary and was never uploaded as a
readable file in this project:

  /favicon.ico
  /icon-16.png
  /icon-32.png
  /icon-180.png
  /site-icon.png            (the grill mark in the sidebar)
  /site.webmanifest
  /og-freddys.jpg           (referenced in <meta property="og:image">)
  /vendor/supabase-js-2.112.4.js
  /vendor/xlsx-0.18.5.min.js

Copy these eight files over from your CURRENT live deploy (or your local
working copy) into the matching paths before you push. Without them:

  - vendor/supabase-js-2.112.4.js missing -> `supabase` is undefined ->
    supabase-config.js throws -> the entire app is dead on every page.
  - vendor/xlsx-0.18.5.min.js missing -> Excel export silently falls back
    to CSV (app.js already handles this gracefully — not fatal, just degraded).
  - icons/manifest/og-image missing -> favicon and link-preview images
    break, nothing else does.

Everything else in this zip — app.js, index.html, settings.html, and every
other page — is the complete, current, correct text content.

WHAT'S IN THIS BUILD (still labeled build 47 — not yet deployed):

  1. Whole-bill discount cap. Settings gained a "Largest custom discount"
     field (discount_max_pct in the database, already live there). Only
     affects a custom typed-in discount; Senior/PWD 20% and Staff 10% are
     always exempt, same rule enforced again server-side in create_order().

  2. Per-item discounts. Each cart line can now carry its own discount,
     independent of the whole-bill one — tap "+ Discount this item" on any
     line. create_order() already supported this (discount_type/amount per
     line); the frontend just never used it before. The two discount modes
     are mutually exclusive by design: setting one clears the other, because
     the server silently ignores the whole-bill discount the moment any line
     has its own.

  3. Same item, mixed discount. "2 of the same dish, only 1 discounted" is
     now expressible: adding a dish only merges into an existing UNDISCOUNTED
     line for it, so a discounted line and a plain line for the same item can
     coexist. Cart lines are now tracked by an internal key rather than item
     id alone, so "+"/"−"/remove/discount always hit the exact line that was
     tapped. Realtime menu-price updates still correctly update every line
     for an item, discounted or not.

Only index.html and settings.html have their <script src="app.js?v=47">
bumped to match. The other pages (menu.html, sales.html, staff.html,
inventory.html, login.html, account.html) still say app.js?v=46 in their
<script> tag — harmless, since there is only one app.js file on the server
and every page loads the same one regardless of the query string — but bump
those too if you want it tidy. After deploying, the browser console should
print:

  Freddy's POS — build 47 (futuristic theme)

If it still prints 46 after a hard refresh, the deploy did not actually
replace app.js on the host.
