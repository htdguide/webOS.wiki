
The `IconInteractions.jsx` file provides utility functions for handling interactions with desktop icons, including dragging, holding, and tapping.

### Code Breakdown

#### 1. Imports
- `DesktopIconConfig`: Configuration for icon behavior and layout.

#### 2. Utility Functions

##### 2.1 `getSnapSize`
- Calculates the snap size for grid-based icon positioning.
- **Formula:** `GRID_SIZE + GRID_GAP`.

##### 2.2 `startHold`
- Initiates a hold action that transitions into dragging if held long enough.
- Starts a timer with `HOLD_THRESHOLD` duration.
- Calls `startDragging` if the timer completes.

##### 2.3 `startDragging`
- Starts the icon dragging process.
- Updates icon position on `mousemove`/`touchmove`.
- Snaps the icon to the nearest grid position upon release.

##### 2.4 `cancelHold`
- Cancels the hold timer if released before `HOLD_THRESHOLD`.

##### 2.5 `handleTap`
- Differentiates between single and double taps.
- Calls `onDoubleClick` if the time between taps is less than `DOUBLE_TAP_DELAY`.

### Event Flow
1. User initiates a mouse or touch press.
2. `startHold` begins the hold timer.
3. If held long enough, `startDragging` is invoked.
4. Dragging updates position in real-time.
5. Release triggers snapping to the nearest grid cell.
6. Taps are handled to distinguish between single and double clicks.

### Optimization Notes
- Efficiently calculates snap positions for consistent icon alignment.
- Prevents drag initiation if the hold timer is canceled in time.
- Uses `passive: false` on touch events to allow drag functionality on mobile devices.
