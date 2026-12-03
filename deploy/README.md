# Google Cloud deployment

Frontend: `https://news-explorer-mykeram.mooo.com`.

The Stage 3 release verification covered frontend DNS, HTTPS, HTTP redirects, SPA fallback, production CORS, and certificate renewal dry runs for both services. The recorded smoke test of release `8b2fdac` covered protected-route redirection, login error feedback, live search, three-card result batches, the signed-out save prompt, and password validation. TripleTen subsequently accepted the final project, and the Stage 3 frontend was merged into `main`. [Final review and pull request](https://github.com/MykeRam/news-explorer-frontend/pull/2#issuecomment-7017954086)

Backend: `https://api.news-explorer-mykeram.mooo.com`.

Use the existing VM in project `news-explorer-511715`, zone `us-central1-a`, instance `instance-20261017-230220`.

## Build locally

From `main`, install with `npm ci`, then run `npm run lint` and `npm run build`. Supply `VITE_NEWS_API_KEY` through the local environment. `VITE_MAIN_API_URL` defaults to the deployed API. Vite includes these variables in the browser bundle. Keep backend secrets on the server.

Upload only the contents of `dist/` to a new release directory under `/var/www/news-explorer-frontend/releases/`. Do not upload environment files, source checkouts, or node_modules. Point `/var/www/news-explorer-frontend/current` at the verified release. Keep the previous release to allow rollback.

## DNS, Nginx, and HTTPS

1. Confirm the VM external IP in Google Cloud. Create an A record for `news-explorer-mykeram.mooo.com` pointing at that IP (currently `35.208.230.37`). Leave the existing API record in place.
2. Copy `nginx.conf` to `/etc/nginx/sites-available/news-explorer-frontend` and enable it with a symlink in `/etc/nginx/sites-enabled/`. Preserve the API site. Run `sudo nginx -t` before `sudo systemctl reload nginx`.
3. Confirm authoritative DNS returns the VM IP and HTTP serves the frontend. Then run `sudo certbot --nginx -d news-explorer-mykeram.mooo.com --redirect`. Review any account or terms prompts interactively.
4. Run `sudo certbot renew --dry-run` and check HTTP redirects to HTTPS. Keep Certbot's resulting TLS configuration on the VM; do not overwrite it with the initial HTTP template on later releases.

The Nginx SPA fallback serves `/saved-news` directly. Hashed assets are cached; index.html is revalidated so new releases can load new asset filenames.

## Backend CORS

Add `https://news-explorer-mykeram.mooo.com` to the backend's existing comma-separated `CORS_ALLOWED_ORIGINS` in its VM environment, preserving the other allowed origins. Restart `news-explorer` and verify a preflight with this exact Origin returns Access-Control-Allow-Origin.

The backend lockfile on `main` pins `body-parser` to `1.20.9` for the security fix. Use a backend revision that includes that merge when installing production dependencies. [Merged backend PR #3](https://github.com/MykeRam/news-explorer-backend/pull/3)

## Acceptance checks

- Confirm the production bundle loads without console errors and searches return real news.
- Register, sign in, refresh, sign out, and retry invalid credentials or temporary failures.
- Open `/saved-news` directly while signed out, while restoring a valid session, and with an expired token. Check browser Back and Forward navigation.
- Save and delete articles; refresh and verify persistence, counts, ranked keywords, account isolation, and duplicate-request protection.
- Check desktop and mobile layouts, modal validation, keyboard focus, empty results, and API errors.
- Record the release commit and the frontend and API verification results.

For later frontend releases, replace the current symlink with the new verified release and keep the existing Nginx TLS and backend configuration. Roll back by pointing the symlink at the previous release.
