## Food Delivery App (Expo + React Native)

A food ordering / delivery UI built with Expo Router, NativeWind (Tailwind), Zustand state, and Appwrite for auth + data.

## Features

- Email/password authentication (Sign up / Sign in)
- Browse promo offers (home)
- Search menu items + filter by categories
- Cart with quantities + customization pricing summary
- Profile screen

## Tech Stack

- Expo (SDK 53) + React Native + TypeScript
- Expo Router (file-based routing)
- NativeWind (Tailwind CSS)
- Zustand (auth + cart stores)
- Appwrite (auth + database)
- Sentry (error reporting)

## Screenshots

![Home screen](assets/screenshots/first.png)
![Search screen](assets/screenshots/second.png)

## Getting Started

### Prerequisites

- Node.js (LTS recommended)
- Expo app dev tooling (this repo uses `npx expo ...`)

### 1) Install dependencies

```bash
npm install
```

### 2) Configure environment variables

This project uses Expo “public” env vars (they must be prefixed with `EXPO_PUBLIC_`). Create a `.env` file in the project root:

```bash
EXPO_PUBLIC_APPWRITE_ENDPOINT=https://YOUR_APPWRITE_ENDPOINT/v1
EXPO_PUBLIC_APPWRITE_PROJECT_ID=YOUR_APPWRITE_PROJECT_ID
```

### 3) Run the app

```bash
npx expo start
```

Helpful shortcuts:

```bash
npm run android
npm run ios
npm run web
```

## Scripts

- `npm run start` — start the Expo dev server
- `npm run android` / `npm run ios` / `npm run web` — run on a specific platform
- `npm run lint` — lint

## Project Structure

- `app/` — routes (Expo Router)
  - `app/(auth)/` — Sign in / Sign up flow
  - `app/(tabs)/` — main tabs (home, search, cart, profile)
- `Components/` — reusable UI components
- `store/` — Zustand stores (auth, cart)
- `lib/` — Appwrite client + data fetching helpers

## Notes

- Sentry is initialized in `app/_layout.tsx`. You can remove/adjust it if you don’t want error reporting during development.
- Menu + categories data are fetched from Appwrite (`lib/appwrite.ts`). Ensure your Appwrite project + collections exist and match the configured IDs.

