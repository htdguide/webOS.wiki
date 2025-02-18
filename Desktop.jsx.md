
The `Desktop.jsx` component renders the main desktop interface with icons arranged according to their priority.

### Code Breakdown

#### 1. Imports
- `React`, `useState`: Core React functionality.
- `DesktopIcon`: Component for rendering individual icons.
- `DesktopIconsController`: List of desktop icons with configurations.
- `DesktopIconConfig`: Provides settings for icon placement.
- `Desktop.css`: Styles for the desktop layout.

#### 2. Icon Position Calculation
- **getPositionFromPriority:**
  - Converts an icon's priority to `(x, y)` coordinates.
  - Uses `GRID_SIZE` and `GRID_GAP` to space icons vertically.

#### 3. State Management
- `selectedIcon`: Tracks the currently selected icon.

#### 4. Event Handlers
- **handleWallpaperClick:** Deselects any selected icon.
- **handleIconClick:** Selects an icon when clicked.

#### 5. Icon Rendering
- Maps through `DesktopIconsController` to render icons.
- Passes position, click, and double-click handlers to each icon.

### Usage
The `Desktop` component is used in `App.jsx` to display application icons.

### Optimization Notes
- Positions icons based on priority to maintain a consistent layout.
- Efficiently handles click and double-click events for opening applications.
