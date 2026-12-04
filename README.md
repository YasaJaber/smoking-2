# Tobacco Shop POS (v2)

A point-of-sale and cashier app for a tobacco shop, built with Expo and React Native. It runs on Android, iOS and web and stores data locally with SQLite.

## Tech stack
- Expo 54, React Native 0.81, TypeScript
- expo-router for navigation (with an auth route group)
- expo-sqlite for local storage
- Zustand for state
- react-native-gifted-charts for charts
- expo-print and expo-sharing for printing and sharing documents

## Project structure
- app: screens and routes
- src/components, hooks, services, stores, db, utils, types, constants

## Backend (server folder)
A sync server that keeps all devices on the same data. Each device works offline on its own local SQLite database. When the internet is back, it pushes its local changes and pulls the others' through the server.

- Stack: Node.js serverless functions on Vercel, MongoDB Atlas (mongodb driver)
- Endpoints: POST /api/sync (two-way sync), GET /api/health, GET /api/stats (document counts per collection)
- Requests are checked with a SYNC_TOKEN sent in the x-sync-token header

Run and deploy (from the server folder):
```
npm install
npm run test:local     # node local.js
npm run dev            # vercel dev
npm run deploy         # vercel --prod
```
Environment variables: MONGODB_URI, MONGODB_DB (optional, default new_place_pos), SYNC_TOKEN. In the app, set the server URL and token in the cloud sync settings.

## Run locally (app)
```
npm install
npx expo start
```

Built by Yasa Jaber.
