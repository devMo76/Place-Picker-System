# PlacePicker

A React application that lets users build a personal collection of places they'd like to visit. Available places are automatically sorted by proximity using the browser's Geolocation API, and selections persist across sessions via localStorage.

## Features

- **Geolocation-based sorting** — available places are ranked by distance from the user's current location using the Haversine formula.
- **Persistent selections** — picked places are saved to `localStorage` and restored on reload.
- **Delete confirmation modal** — removing a place triggers a dialog with an animated progress bar that auto-confirms after 3 seconds.
- **Portal-based modal** — the confirmation dialog is rendered outside the main DOM tree using React Portals for proper layering and accessibility (`<dialog>` element with `showModal`).

## Technologies

| Technology | Purpose |
|---|---|
| **React 19** | UI library — components, state management, and rendering |
| **Vite** | Development server and production bundler |
| **JavaScript (ES Modules)** | Application language with modern `import`/`export` syntax |
| **CSS** | Styling |
| **ESLint** | Code linting with React-specific plugins |

## Key React Concepts Used

- **`useState`** — managing picked places, available places, modal visibility, and progress bar countdown.
- **`useEffect`** — fetching geolocation on mount, setting up timers/intervals, and syncing the modal's open/close state.
- **`useRef`** — holding a reference to the `<dialog>` DOM element and tracking the currently selected place ID without triggering re-renders.
- **`useCallback`** — memoizing the remove handler to keep the `useEffect` dependency array stable.
- **`createPortal`** — rendering the modal into a dedicated `#modal` DOM node outside the React root.
- **`localStorage`** — persisting user selections between sessions.
- **Geolocation API** — `navigator.geolocation.getCurrentPosition` to retrieve the user's coordinates.

## Project Structure

```
src/
├── App.jsx                      # Root component — place selection, removal, and geolocation logic
├── main.jsx                     # React entry point
├── index.css                    # Global styles
├── data.js                      # Static list of available places
├── loc.js                       # Haversine distance calculation and sorting
├── assets/                      # Images (place photos, logo)
└── components/
    ├── Places.jsx               # Renders a titled grid of place cards
    ├── Modal.jsx                # Portal-based <dialog> wrapper
    ├── DeleteConfirmation.jsx   # Confirmation prompt with auto-confirm timer
    └── ProgressBar.jsx          # Animated countdown progress bar
```

## Getting Started

```bash
# Install dependencies
npm install

# Start the development server
npm run dev

# Build for production
npm run build

# Preview the production build
npm run preview
```
