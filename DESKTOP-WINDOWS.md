# School MAMD Desktop (Windows)

This folder-level desktop setup packages the existing School MAMD web application in a secure Electron window.

## Development

1. Install Node.js 22 or newer.
2. Run `npm install`.
3. Run `npm start`.

## Build the Windows installer

Run:

```bash
npm install
npm run build:win
```

The NSIS installer is generated in `release/`.

The app loads the local `index.html` file. Browser local storage is kept in Electron's per-user application data directory. The existing Cloudflare API remains the cloud-sync endpoint, so cloud sign-in and synchronization require an internet connection. The core local app can open without the website being hosted.

The GitHub Actions workflow also builds the Windows installer automatically when desktop source files change, or manually through Actions > Build School MAMD for Windows > Run workflow.
