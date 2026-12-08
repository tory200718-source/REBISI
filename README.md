# REBISI — installable mobile app starter

**Tagline:** Learn Rebisi. Preserve the culture.

This is a first working Progressive Web App (PWA) starter. It includes:
- Mobile-first interface in traditional-inspired terracotta, cream and gold
- Learn, Practice, Culture and Progress sections
- Six starter lesson placeholders
- Local progress saving
- Web app manifest and app icons
- Service worker for basic offline caching

## Important language-content note
The lesson topics are scaffolding, not verified language lessons. Do not publish guessed translations. Add Rebisi vocabulary, translations, tone/pronunciation notes and audio only after a fluent Rebisi speaker checks them.

## Preview locally
Open `index.html` in a browser. Service-worker installation and PWA installability require a secure HTTPS website (or localhost).

## Publish using an iPhone: GitHub Pages route
1. In Safari, sign in to GitHub or create an account at https://github.com.
2. Create a new **public** repository named `rebisi`.
3. Use **Add file → Upload files** and upload the contents of this folder (index.html, manifest.webmanifest, sw.js and icons folder). If uploading from iPhone Files, first unzip `REBISI-starter.zip` in the Files app.
4. Commit the files to the `main` branch.
5. In the repository, open **Settings → Pages**.
6. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
7. Wait for GitHub Pages to publish. Your address will look like `https://YOUR-USERNAME.github.io/rebisi/`.
8. Open that address in Safari on your iPhone. Tap **Share → Add to Home Screen**. If shown, leave **Open as Web App** enabled, then tap Add.

GitHub's mobile interface may place menus differently. Keep the repository public if using the free GitHub Pages option. Do not upload private recordings or personal information to a public repository.

## Updating the app
Edit `index.html` and upload the revised file to the repository. The service-worker cache name can be incremented (for example `rebisi-v2`) when changing core files, to prompt clients to use the new cache.

## Before public launch
- Get consent from speakers before recording or publishing their voices.
- Verify all language entries with fluent Rebisi speakers.
- Add attribution/credits if contributors request it.
- Test installation and offline use on both iPhone and Android.
- Add a privacy notice before collecting accounts, analytics or user-submitted recordings.
