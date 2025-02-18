
The `Wallpaper.jsx` component handles the display of the desktop background, supporting both static images and videos.

### Code Breakdown

#### 1. Imports
- `React`, `useState`: Core React functionality.
- `Wallpaper.css`: Styles for the wallpaper component.
- `SequoiaSunriseImage`: The default wallpaper image.

#### 2. Component Definition
The `Wallpaper` component uses state to manage the loading status of the video background.

- **Static Image:**
  - The `img` element with the class `wallpaper-fallback` is always rendered.
- **Video Background:**
  - The `video` element overlays the image and plays automatically.
  - The video is shown once it has loaded successfully.

#### 3. State Management
- `isVideoLoaded`: Tracks whether the video has been loaded.
- **Loading Detection:**
  - On `onLoadedData`, the state is set to true, making the video visible.
  - If the video fails to load, the static image remains visible.

### Styling (from Wallpaper.css)
- **Fallback Image:** Covers the screen when the video is hidden.
- **Video:** Scales to cover the entire background.
- **Positioning:** Fixed to stay behind other components.

### Usage
The `Wallpaper` component is rendered within `main.jsx` to provide the desktop background.