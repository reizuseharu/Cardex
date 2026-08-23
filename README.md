# Cardex

Look up any Yu-Gi-Oh! card by passcode, Konami ID, or fuzzy name — checks all
three live against the [YGOPRODeck API](https://ygoprodeck.com/api-guide/).
No build step, no dependencies beyond two CDN font requests.

```
index.html          the whole app
site.webmanifest     name/icon info for "add to home screen"
favicon.ico          16/32/48 favicon
icons/               PNG icon set (16 → 512) used by the manifest + favicon links
CNAME                tells GitHub Pages which custom domain to serve
.nojekyll             skips Jekyll processing (plain static site)
```

## Deploy to GitHub Pages

1. **Push this folder to a new repo** (public), root of the `main` branch —
   the repo name itself doesn't matter, the domain comes from `CNAME`.

2. **Repo → Settings → Pages**
   - Source: *Deploy from a branch*
   - Branch: `main`, folder `/ (root)`
   - Under **Custom domain**, enter `cardex.reizu.dev` and save. (The `CNAME`
     file is already in the repo, so GitHub should pick it up automatically —
     re-entering it in the UI just kicks off GitHub's DNS check.)

3. **At your DNS provider for `reizu.dev`**, add:

   | Type  | Host    | Value                          |
   |-------|---------|---------------------------------|
   | CNAME | `cardex`| `<your-github-username>.github.io` |

   Same pattern you'd have used for `deckoder.reizu.dev`.

4. **Wait for DNS to propagate** (usually minutes, can take a few hours).
   Check with:
   ```
   dig cardex.reizu.dev CNAME +short
   ```

5. Back in **Settings → Pages**, once GitHub shows the domain verified, tick
   **Enforce HTTPS**. The certificate can take a little while to provision
   after DNS first resolves — if the checkbox is greyed out, wait and refresh.

That's it — no Actions workflow needed, it's a static site.

## Local preview

Opening `index.html` directly (double-click) works fine for searching, since
that's just `fetch()` calls to the API. For the favicon/manifest to resolve
exactly as they will in production, serve the folder instead:

```
python3 -m http.server -d cardex 8000
```
