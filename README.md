# Freddy's POS — deploy tree

Point of sale for Freddy's Seafood Grill & Restaurant, Pagsanjan, Laguna.
- **Build:** 47

## Files

vercel.json         Headers, caching, build settings
_headers            The same headers for Netlify or Cloudflare
netlify.toml        Netlify equivalent — ignored by Vercel
robots.txt          Keeps the till out of search results
```

`_headers` and `netlify.toml` are listed in `.vercelignore` and are kept only
so moving host does not quietly change the security headers.
