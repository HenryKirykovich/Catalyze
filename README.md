# Cat Collection App

This is a 3-page React Native application built using Expo and Supabase as part of the Bellevue College course DEV 272 - Server Side Web Development.

## Demo & Preview

**Preview via Expo**  
[View latest update](https://expo.dev/preview/update?message=add%20displaying%20pictures%20on%20add%20detect%20breed&updateRuntimeVersion=1.0.0&createdAt=2025-06-16T02%3A42%3A31.602Z&slug=exp&projectId=5e72242f-4cee-473d-bb5f-f4a56cf35839&group=9c39fbf1-73d6-458a-bf0c-421d9868eaff)  
 


This link opens a live version of the app and displays a QR code for mobile access.

### How to Try the App (Client Instructions)

#### Option 1: 📱 Using Expo Go (Recommended)
1. Install the **Expo Go** app on your phone: [expo.dev/client](https://expo.dev/client)
2. Open this link on desktop: [https://expo.dev/@groo21021984/catalyze](https://expo.dev/preview/update?message=Updated%20client%20version%3A%20June%2020&updateRuntimeVersion=1.0.0&createdAt=2025-06-22T04%3A03%3A06.306Z&slug=exp&projectId=5e72242f-4cee-473d-bb5f-f4a56cf35839&group=1a540d3e-70f3-4941-b71c-40ed7ebbef63)
3. Scan the QR code using the **Expo Go** app
4. The app will load instantly — no installation needed

#### Option 2: 🟢 Android APK (optional)
If the client doesn’t want to install Expo Go, a separate `.apk` can be built and shared using `eas build`.

---

## How the AI breed detection works

1. The user takes a photo or picks one from the gallery (Expo Image Picker).
2. The app sends the image (base64) to my backend API (`/analyze`).
3. The backend calls the OpenAI vision API and asks for the cat's breed, description, and origin.
4. The answer is checked for the three required fields (`title`, `description`, `origin`); incomplete answers are rejected.
5. The fields pre-fill the "Add New Cat" form; the cat and its photo are saved in Supabase (PostgreSQL + Storage).

```
Phone (React Native / Expo)  ->  Backend API  ->  OpenAI API
          |
          +--> Supabase (database + image storage)
```

The OpenAI key is kept on the server side only (backend environment / Supabase secret) and is not shipped in the app.
OpenAI is used as a ready-made API feature; I did not train or host my own model.
The `/analyze` backend service itself is not part of this repository.

## Pages

1. Home Screen – List of all cats with a search bar and filter  
2. Cat Details – Details of selected cat (origin, description, image)  
3. Add New Cat – Form to add a new cat (with validation and image upload)

## Technologies Used

| Technology           | Purpose                                |
|----------------------|----------------------------------------|
| Expo Router          | App navigation (tabs, stack, layout)   |
| React Native         | Building cross-platform UI             |
| Supabase             | Database and file/image storage        |
| OpenAI API (GPT-4o)  | Cat breed analysis from a photo        |
| TypeScript           | Type safety and scalability            |
| Jest + Testing Library | Component and UI testing            |
| ESLint + Prettier    | Code quality and formatting            |
| Husky                | Pre-commit hook to run lint and tests  |

## Features Implemented

- Global Context API to manage cat data
- Supabase integration for backend services
- Favorites toggle with persistent state
- Real-time image upload using Expo Image Picker
- Testing setup with Jest and RTL
- Code validation via ESLint and Prettier
- Git hooks with Husky for commit safety

## Known limitations / next steps

- Add authentication checks to the AI endpoint and rate limiting
- Use HTTPS for the backend address (currently configurable via `EXPO_PUBLIC_API_URL`)
- Add tests for the AI result validation and the new-cat form
- Use React Query for data fetching (it is installed but not used yet)

## What I Learned

- Connecting a front-end app to a real backend (Supabase)
- Structuring a React Native app using modern Expo practices
- Implementing global state using React Context
- Writing and running unit tests in a mobile environment
- Using pre-commit hooks to maintain code quality

## Developer

**Henadzi Kirykovich**  
Student, Software Development – Bellevue College  
DEV 272 – Spring 2025
