# MediaHub-Releases

MediaHub client downloads (Windows, Android). Download page: https://pedramdev.github.io/MediaHub-Releases/

This public repository also builds and tests the private MediaHub source, because public
repositories get GitHub Actions minutes for free.

## Workflows (Actions tab → Run workflow)

- **build**: builds Windows + Android. With *publish* on and a *version* (e.g. `1.0.0`) it creates
  release `v<version>`, writes `latest.json` and updates the download page. Running it again for the
  same version replaces the files.
- **test**: backend build + end-to-end smoke test on PostgreSQL, backend Docker image, client
  analyze + unit tests. Run it before every release.

## Settings (Settings → Secrets and variables → Actions)

| Name | Kind | Needed for |
|---|---|---|
| `SOURCE_REPO_TOKEN` | secret | everything: fine-grained token, read-only *Contents* on `PedramDev/MediaHub` |
| `API_BASE_URL` | variable | publishing: the backend's `https://` address baked into the app |
| `ANDROID_KEYSTORE_BASE64`, `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS`, `ANDROID_KEY_PASSWORD` | secrets | publishing: Android signing key. Keep a copy of the keystore safe: without the same key, users cannot update the app |

One-time: **Settings → Pages → Deploy from a branch → `main` / `(root)`**. The workflow cannot
turn Pages on by itself and warns while it is off.
