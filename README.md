## AiTestRunner (Electron)

Electron-based desktop app for running AI tests.

### Prerequisites
- Node.js 18+ (LTS recommended)
- npm 8+
- Windows 10/11 for bundled installer (NSIS)

### Getting Started (Run Locally)
1. Open PowerShell
2. Navigate to the project root:
   ```bash
   cd "C:\Bennys\AutoProjects\Qshure\AiCompFeElectronJs"
   ```
3. Install dependencies:
   ```bash
   npm install
   ```
4. Start the Electron app (development):
   ```bash
   npm start
   ```

This uses the script defined in `package.json`:
```6:9:c:\Bennys\AutoProjects\Qshure\AiCompFeElectronJs\package.json
  "scripts": {
    "start": "electron .",
    "build": "electron-builder"
  },
```

### Build an Installer (Windows)
Create a packaged installer using electron-builder:
```bash
npm run build
```
Output will be in `dist\`. The Windows target is NSIS as configured in `package.json`.

### Project Structure (key files)
- `main.js` — Electron main process entry
- `index.html` — Main UI
- `record.html`, `saved-tests.html`, `edit-test.html` — Additional pages
- `iconFiles/` — App icons and assets
- `package.json` — Scripts and build config

### Troubleshooting
- If Electron isn’t found:
  ```bash
  npx electron .
  ```
- If installs fail, remove lockfile and modules, then reinstall:
  ```bash
  rd /s /q node_modules
  del package-lock.json
  npm install
  ```
- For corporate proxies, configure npm proxy settings before `npm install`.

### Tech
- Electron: ^36.7.0
- electron-builder: ^26.0.12

### License
MIT


