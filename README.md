# Today

A private, local-first personal productivity app built for Rodrigo.

## Features

- One-page daily workspace
- Quick capture for tasks, meetings, reminders, and follow-ups
- Global search
- Command palette (`Cmd/Ctrl + K`)
- Daily journal
- 25-minute focus timer
- Light, dark, and system themes
- Local browser persistence
- JSON export/import backup
- Automatic migration from earlier Rodrigo OS versions

## Run locally

```bash
npm install
npm run dev
```

## Build

```bash
npm install
npm run build
```

## Deploy to Vercel

Import the GitHub repository into Vercel. Vercel will detect Vite automatically.

Build command: `npm run build`

Output directory: `dist`

## Privacy

All app data is stored in the browser using `localStorage`. No account, server, analytics, or remote database is used.
