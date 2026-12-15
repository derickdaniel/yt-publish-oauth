# YT Publish Auto — OAuth verification pages

This public repository contains the informational homepage and privacy policy for **YT Publish Auto**, a privately operated YouTube publishing automation tool.

It intentionally contains no application source code, OAuth client secrets, refresh tokens, account identifiers, or other credentials.

## Published pages

Once GitHub Pages is enabled:

- Homepage: https://derickdaniel.github.io/yt-publish-oauth/
- Privacy policy: https://derickdaniel.github.io/yt-publish-oauth/privacy.html

## Enable GitHub Pages

1. Open this repository on GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**.
4. Select branch **main** and folder **/(root)**.
5. Click **Save**.
6. Wait for the Pages deployment to complete, then open both URLs above and confirm they load over HTTPS.

The first deployment can take a few minutes. Do not submit the URLs to Google OAuth until both pages are publicly reachable.

## Google OAuth Branding

Use these values after the Pages deployment is live:

| Google OAuth field | Value |
|---|---|
| App name | YT Publish Auto |
| Homepage URL | https://derickdaniel.github.io/yt-publish-oauth/ |
| Privacy policy URL | https://derickdaniel.github.io/yt-publish-oauth/privacy.html |
| Support email | derickdaniel44@gmail.com |
| Developer contact email | derickdaniel44@gmail.com |

If Google asks for an authorized domain, follow the exact verification instructions shown in Google Cloud Console. Do not assume that entering a URL alone verifies domain ownership.

## Maintenance

Keep the homepage and privacy policy accurate if the application's functionality, OAuth permissions, data storage, or contact details change. Never commit OAuth client secrets, refresh tokens, or private application configuration to this repository.
