### Music Player

A modern React music player built with Vite. It lets you play a curated list of songs, browse all tracks, and create custom playlists that are persisted in `localStorage`.

### Features

- **Now playing panel**: Central `MusicPlayer` with title, artist, current time, duration, and progress bar.
- **Playback controls**: Play / pause, previous / next track, and seek within the current song.
- **Volume control**: Adjustable volume slider with live updates.
- **Song library view**: `AllSongs` page that lists all available tracks with title, artist, and duration.
- **Playlists**: Create, view, and delete playlists; add songs to playlists and play them from there.
- **Search in playlists**: Search songs when adding to a playlist, excluding tracks already in that playlist.
- **Persistent playlists**: Playlists are saved to `localStorage` (`musicPlayerPlaylists` key), so they survive page reloads.
- **Routing & navigation**: `Navbar` with routes for All Songs (`/`) and Playlists (`/playlists`) using `react-router`.
- **Global music state**: Shared state for current track, time, playback, volume, and playlists via `MusicContext`.

### Tech Stack

- **Frontend**: React 19 with functional components and hooks.
- **Routing**: `react-router` (v7).
- **Build tool**: Vite.
- **State management**: React Context (`MusicContext`) + hooks.
- **Persistence**: Browser `localStorage` for playlists.

### Project Structure (key parts)

- **`src/App.jsx`**: Wraps the app with `BrowserRouter` and `MusicProvider`; renders `Navbar`, `MusicPlayer`, and the main content routes.
- **`src/contexts/MusicContext.jsx`**:
  - Holds the song list and playback state (`currentTrack`, `currentTrackIndex`, `currentTime`, `duration`, `isPlaying`, `volume`).
  - Exposes helpers like `play`, `pause`, `nextTrack`, `prevTrack`, `handlePlaySong`, `formatTime`.
  - Manages playlists (`createPlaylist`, `addSongToPlaylist`, `deletePlaylist`) and syncs them to `localStorage`.
- **`src/components/MusicPlayer.jsx`**: UI around the HTML `<audio>` element, binding context state to playback, progress, and volume.
- **`src/components/AllSongs.jsx`**: Displays the full songs list and lets you start playback by clicking a song card.
- **`src/components/Playlists.jsx`**: Create playlists, search songs to add, and play songs from a playlist.
- **`src/components/Navbar.jsx`**: Top navigation bar with links to All Songs and Playlists.

### Getting Started

#### Prerequisites

- **Node.js** (LTS recommended, e.g. 18+)
- **npm** (comes with Node) or another compatible package manager

#### Install dependencies

```bash
npm install
```

#### Run the development server

```bash
npm run dev
```

Vite will print a local URL (usually `http://localhost:5173`). Open it in your browser to use the music player.

#### Build for production

```bash
npm run build
```

#### Preview the production build

```bash
npm run preview
```

### How It Works (high level)

- **Songs data**: Defined as a static array in `MusicContext` with `id`, `title`, `artist`, `url`, and `duration`.
- **Playback**:
  - `MusicPlayer` controls an `<audio>` element via `ref`.
  - Time and duration are tracked via `loadedmetadata`, `canplay`, `timeupdate`, and `ended` events.
  - When a song ends, `nextTrack` is called to automatically move to the next track.
- **Playlists**:
  - Each playlist has `id`, `name`, and `songs`.
  - Adding/removing playlists updates `localStorage`.
  - `Playlists` shows a search box for adding songs that match the query and are not already in the selected playlist.

### Customization

- **Songs list**: Edit the `songs` array in `src/contexts/MusicContext.jsx` to change or add tracks (make sure file paths under `public/songs` match the `url` field).
- **Styling / layout**: Update your CSS (e.g. global styles or component-level styles) to change the look and feel of the player and pages.
- **Behavior**: Extend `MusicContext` and components as needed (e.g. shuffle, repeat, removing songs from playlists).

### Notes

- This project assumes your audio files are served from the `public/songs` directory matching the URLs used in `MusicContext`.
- Playlists are stored per-browser via `localStorage`; clearing site data will reset them.
