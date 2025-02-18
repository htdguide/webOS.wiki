
The `MenuBar.jsx` component displays a navigation bar at the top of the application.

### Code Breakdown

#### 1. Imports
- `React`: Core React library for functional component.
- `MenuBar.css`: Styles for the menu bar.

#### 2. Component Definition
- Renders a `div` with the class `menu-bar`.
- Contains two sections:
  - **menu-left:** Contains clickable links.
  - **menu-right:** Displays the username.

#### 3. Menu Items
- **Home:** Links to the root path `/`.
- **LinkedIn:** Links to the user's LinkedIn profile.
- **GitHub:** Links to the user's GitHub profile.

#### 4. Username Display
- Displays the username `htdguide` in the top-right corner.

### Usage
The `MenuBar` component is included in `App.jsx` to provide consistent top-level navigation.

### Optimization Notes
- The links open in the current tab.
- Clean and minimal design with hover effects for better user experience.
