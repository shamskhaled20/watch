# WishList - TMDB Watchlist App

A cross-platform Expo app to browse/search TMDB titles and manage a persistent watchlist.

## Features

✅ **Architecture & Routing**
- Shared route for Movie Details screen accessible from both Home and Search tabs
- File-based routing with Expo Router
- Tab navigation (Home, Search)

✅ **Data & Functionality**
- TMDB API integration for trending and popular movies
- Search functionality with real-time results
- Persistent watchlist using AsyncStorage
- Full TypeScript type safety

✅ **Optional Enhancements**
- Persistent dark mode with theme toggle (light/dark/auto)
- Infinite scrolling with pagination
- Loading skeletons, empty states, and error handling
- Beautiful, modern UI with proper theming

## Tech Stack

- **React Native** (Expo managed workflow)
- **Expo Router** (file-based routing)
- **TypeScript** (full type safety)
- **AsyncStorage** (local persistence)
- **TMDB API** (movie data)

## Project Structure

```
wish/
├── app/
│   ├── _layout.tsx          # Root layout with shared routes
│   ├── (tabs)/
│   │   ├── _layout.tsx      # Tab navigator
│   │   ├── index.tsx        # Home screen (trending/popular)
│   │   └── explore.tsx     # Search screen
│   └── movie/
│       └── [id].tsx         # Shared Details screen
├── components/
│   ├── movie-card.tsx      # Reusable movie card component
│   ├── loading-skeleton.tsx # Loading state component
│   ├── empty-state.tsx      # Empty state component
│   ├── error-state.tsx      # Error state component
│   └── theme-toggle.tsx     # Theme switcher
├── services/
│   ├── tmdb.ts             # TMDB API service
│   ├── watchlist.ts        # Watchlist persistence
│   └── theme.ts            # Theme persistence
├── hooks/
│   ├── use-watchlist.ts    # Watchlist hook
│   └── use-color-scheme.ts # Enhanced color scheme hook
└── types/
    └── tmdb.ts             # TMDB API types
```

## Setup

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Configure TMDB API Key (optional):**
   The app includes a demo API key. For production, create a `.env` file:
   ```
   EXPO_PUBLIC_TMDB_API_KEY=your_api_key_here
   ```

3. **Run the app:**
   ```bash
   npm start
   ```

## Usage

### Home Screen
- Browse trending or popular movies
- Toggle between "Trending" and "Popular" categories
- Tap any movie card to view details
- Pull to refresh
- Infinite scroll loads more movies automatically

### Search Screen
- Enter a movie title in the search bar
- View search results in real-time
- Tap any movie card to view details
- Infinite scroll for paginated results

### Movie Details
- View full movie information
- Add/remove from watchlist
- See genres, ratings, and overview
- Navigate back while keeping tab navigation visible

### Watchlist
- Movies are persisted locally using AsyncStorage
- Access watchlist status from any movie details screen
- Data persists across app restarts

### Theme
- System default theme support
- Persistent theme preference (light/dark/auto)
- Automatically adapts to system theme changes

## EAS Build & Submit

### Quick Start for Preview Builds

```bash
# 1. Install EAS CLI globally
npm install -g eas-cli

# 2. Login to Expo
eas login

# 3. Build preview for Android (APK)
npm run build:preview:android
# OR: eas build --profile preview --platform android

# 4. Build preview for iOS Simulator
npm run build:preview:ios
# OR: eas build --profile preview --platform ios

# 5. Build for both platforms
npm run build:preview:all
# OR: eas build --profile preview --platform all
```

### Getting Build URLs

After the build completes:
- ✅ You'll receive a **download URL** in the terminal
- ✅ Visit the build page at: `https://expo.dev/accounts/[your-username]/projects/wish/builds`
- ✅ Share the public URL with stakeholders
- ✅ QR codes available for easy access

### Build Profiles

- **Preview**: APK for Android, Simulator build for iOS (internal distribution)
- **Production**: AAB for Android, App Store build for iOS (requires certificates)

📖 See `EAS_BUILD_GUIDE.md` for detailed instructions.

## API Reference

The app uses The Movie Database (TMDB) API:
- Trending Movies: `/trending/movie/day`
- Popular Movies: `/movie/popular`
- Search Movies: `/search/movie`
- Movie Details: `/movie/{id}`

## License

MIT
