# CLAUDE.md

This folder is the **robdegeorge.com** website, deployed with GitHub Pages. It is meant to become the
GitHub *user site* repo **`RobDeGeorge/RobDeGeorge.github.io`**. That exact repo name matters:
once the user site has a custom domain, every project Pages site on the account (for example OCTAVE)
is served under that domain at `/<RepoName>/`.

- `public/` is published as-is by `.github/workflows/deploy.yml`, with no build step. This is the
  same pattern as `@XenoXanadu@`.
- `public/CNAME` is `robdegeorge.com`. `public/.nojekyll` turns off Jekyll.
- `public/index.html` is a placeholder homepage on purpose. Keep it small until there is a real plan
  for it.
- `public/octave/index.html` redirects the lowercase `/octave/` to `/OCTAVE/`; `public/octave/wiki/index.html` redirects `/octave/wiki/` to `/OCTAVE/wiki/` (the wiki moved under the app demo).
- `public/commandcreation/index.html` redirects `/commandcreation/` to `/CommandCreation/`. That is
  the CommandCreation repo's project site, served from its `gh-pages` branch, which
  `../_CommandCreation/scripts/deploy-site.sh` force-pushes (landing page + the WebAssembly build).
- `public/perihelion/index.html` redirects `/perihelion/` to `/Perihelion/`, the Perihelion repo's project site. That repo's
  `website.yml` workflow builds it from `web/` and pushes it to its `gh-pages` branch.
- `public/windowspace/index.html` and `windowspace.py` are build output, not source: copies of `dist/windowspace.html` and `dist/windowspace.py` from the
  WindowSpace repo. Change it there, rebuild, and copy it here. That repo has no Pages site of its own.

## Where the OCTAVE wiki comes from (not this repo)

The wiki **source stays in `../_OCTAVE/wiki/`**. OCTAVE's rules require wiki updates in the same
commit as code changes, so do not copy the wiki into this folder. `../_OCTAVE/.github/workflows/wiki-pages.yml`
publishes it as the OCTAVE *project* site, which shows up at `robdegeorge.com/OCTAVE/` once this user
site owns the domain.

## Domains

- `robdegeorge.com` is the canonical address and points to GitHub Pages.
- `www.robdegeorge.com` is a CNAME to `robdegeorge.github.io`. GitHub redirects it to the apex.
- `robertdegeorge.com` (and `www.`) **redirect** to `https://robdegeorge.com` using Squarespace domain
  forwarding (301, keep the path). It is not a second copy of the site, because a Pages site can
  only have one custom domain.
- Both domains were bought at **Squarespace Domains**.

## Launch checklist (status as of 2026-10-13: steps 1–4 and 6 done, robdegeorge.com live on HTTPS; step 5 (robertdegeorge.com forwarding) and the step 7 smoke test of it still to do)

Note: GitHub turned on Pages for this repo in legacy branch mode the moment it was created, so it was
switched to `build_type=workflow` with a PUT. The custom domain (`cname`) is held back until DNS points
at GitHub. Setting it earlier makes `robdegeorge.github.io` redirect to a domain that still serves Squarespace.

1. ✅ **OCTAVE side** (in `../_OCTAVE`): commit and push `.github/workflows/wiki-pages.yml` and the
   `wiki/development.html` note. Turn on Pages with source "GitHub Actions":
   `gh api -X POST repos/RobDeGeorge/OCTAVE/pages -f build_type=workflow`
   Then run the workflow (`gh workflow run wiki-pages.yml -R RobDeGeorge/OCTAVE`) and check
   `https://robdegeorge.github.io/OCTAVE/`.
2. ✅ **This repo**: initial commit, then `gh repo create RobDeGeorge/RobDeGeorge.github.io --public --source . --push`.
   Turn on Pages the same way (`gh api -X POST repos/RobDeGeorge/RobDeGeorge.github.io/pages -f build_type=workflow`).
   Then set the custom domain: `gh api -X PUT repos/RobDeGeorge/RobDeGeorge.github.io/pages -f cname=robdegeorge.com`.
3. ✅ **Verify the domain on GitHub first** (this blocks domain takeover): github.com → Settings (account)
   → Pages → Add a domain → `robdegeorge.com`. GitHub shows a TXT record
   (`_github-pages-challenge-RobDeGeorge`) to add in Squarespace. Click Verify after it propagates.
4. ✅ **Squarespace DNS for robdegeorge.com** (Domains → robdegeorge.com → DNS):
   - Delete the "Squarespace Defaults" preset records, because they conflict. Keep the "Domain Connect"
     and "Email Security" presets (the latter blocks spoofed mail from the domain).
   - Add custom records:
     - `@` A → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
     - `@` AAAA → `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153`
     - `www` CNAME → `robdegeorge.github.io`
     - the TXT verification record from step 3
5. **Squarespace for robertdegeorge.com**: Domain forwarding → `https://robdegeorge.com`, permanent
   (301), forward the path, and include `www`. Confirm that `https://robertdegeorge.com` (HTTPS, not
   only HTTP) forwards without a certificate warning.
6. ✅ Once GitHub has issued the certificate (Settings → Pages shows it, which can take up to about an
   hour after DNS), tick **Enforce HTTPS**:
   `gh api -X PUT repos/RobDeGeorge/RobDeGeorge.github.io/pages -F https_enforced=true`
7. Smoke test: `https://robdegeorge.com/`, `/octave/` → `/OCTAVE/`, `/OCTAVE/settings-ui.html`, wiki
   search, `www.` → apex, `robertdegeorge.com/octave/` → `robdegeorge.com/octave/`.

Update this checklist as steps are completed, and delete it once the site is live.
