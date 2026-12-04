# Smart Attendance System

A browser-based attendance dashboard for employee registration, camera-assisted attendance scanning, and attendance-log review. The interface is built with React, TypeScript, and Vite, with Gemini-powered image matching and a light/dark theme.

## Features

- Dashboard with attendance summaries and visualizations
- Employee registration with a reference photo
- Camera-based attendance kiosk that compares a captured frame with registered reference photos
- Attendance history with statuses such as Present, Late, and Excused
- Light and dark themes
- Browser-local persistence for registered users, attendance records, and theme preference

> **Demo limitations:** The recognition service checks at most five registered users per scan. This project is a demo, not a production biometric or timekeeping system. AI image matching can be inaccurate; provide a manual review process before relying on attendance results.

## Requirements

- Node.js (current LTS recommended) and npm
- A Gemini API key for the recognition feature
- A modern browser with camera access

## Run locally

From the application directory (`smart-attendance-system`):

```bash
npm install
```

Create a `.env.local` file in that directory and add your Gemini API key:

```env
GEMINI_API_KEY=your_gemini_api_key
```

Start the development server:

```bash
npm run dev
```

Open the local URL printed by Vite (by default, `http://localhost:3000`). Camera access generally requires a secure context: use `localhost` for local development and HTTPS when deployed.

## Build and preview

```bash
npm run build
npm run preview
```

The production build is written to `dist/`.

## Data and privacy

Registered user details, reference photos, and attendance records are saved in the browser's `localStorage` on the device being used. Clearing browser storage removes this data; it is not automatically synchronized across devices. The recognition integration sends the captured frame and up to five reference photos to the configured Gemini API for comparison. Obtain appropriate consent before using photos, avoid real personal data in demos, and review the applicable privacy and biometric-data requirements for your use case.

**API key security:** This Vite configuration injects the Gemini key into client-side code, so it must not be treated as a secret in a deployed client app. Restrict the key and its permitted APIs, monitor usage, and use a server-side integration for production rather than exposing a privileged key in the browser.

## Tech stack

- React 19 and TypeScript
- Vite 6
- Google GenAI SDK (`gemini-2.5-flash`)
- Recharts and Lucide React
