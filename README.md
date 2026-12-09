# LAN Share

Private, local-network file sharing hosted by a computer on your Wi-Fi.

## Run it

```bash
npm install
npm run dev
```

Open the Vite URL on the host computer. For another device on the same Wi-Fi, use the LAN address printed by the Node server (for example `http://192.168.x.x:3000`). Keep the host computer awake and connected to the same network.

For a production build:

```bash
npm run build
npm start
```

## What it supports

- Upload and download any file type selected by the device's file picker.
- MP3/audio playback and supported video previews with HTTP byte-range streaming.
- Private folders, account sign-in, folder membership and per-file deletion permissions.
- Drag-and-drop on desktop and a normal file-picker flow on touch devices.
- Large uploads (default per-file limit: 20 GiB) and up to 50 files per request.
- A health endpoint at `/api/health` and transfer capability metadata at `/api/capabilities`.

Set `LAN_SHARE_UPLOAD_DIR`, `LAN_SHARE_DATA_DIR`, `LAN_SHARE_MAX_FILE_BYTES` and `PORT` to tune storage, limits and the listening port. Back up both the data directory and uploads directory.

## Device access and important limits

LAN Share runs on one host. Other devices connect to that host and can upload files they explicitly select or download files in folders shared with their account. It does **not** silently scan another device's storage, read private app data, or bypass operating-system permissions.

- Windows, macOS, Android and modern iOS/iPadOS: use the browser file picker to select files, subject to that OS/browser's permissions.
- Older iPads: the original iPad is limited to iOS 5 and its built-in Safari does not support standard web file uploads. Apple's archived Safari guide states that Safari file uploads are supported on iOS 6 and later. It can still open compatible pages and download/stream supported media, but sending files from an original iPad requires a compatible third-party file-transfer/browser app or a computer-mediated route. It cannot be made equivalent to a modern iPad using frontend code alone.
- Playback depends on the device's supported media codecs. An MP4 container is not a guarantee that every video codec inside it can play.

For best compatibility, use a simple LAN URL, avoid huge page bundles on legacy devices, and test the exact iPad/browser combination before relying on it.

## Security notes

Accounts and file metadata are stored locally; passwords are salted and hashed, session tokens are stored as hashes, folder access is checked server-side, uploads are size-limited, and sign-in endpoints are throttled. Do not expose the server directly to the public internet without adding HTTPS, network access controls and a production-grade persistent database. Only share folders with people you trust.
