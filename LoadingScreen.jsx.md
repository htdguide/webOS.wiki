The `LoadingScreen.jsx` component displays a loading animation during the application initialization phase.

### Code Breakdown

#### 1. Imports
- `React`: React library for creating the component.
- `LoadingScreen.css`: Styles specific to the loading screen.
- `loadingCircle.gif`: Animated GIF displayed during loading.

#### 2. Component Definition
The component returns a `div` with the class `loading-screen` containing an `img` element.

- **Container:**
  - The `div` element with the `loading-screen` class serves as the container.
- **Image:**
  - The `img` element displays the animated GIF and provides alternative text.

#### 3. Styling (from LoadingScreen.css)
- The loading screen is centered on the page.
- A blurred, semi-transparent background is applied.
- The `loading-gif` has reduced opacity for a subtle effect.

### Usage
This component is used in `main.jsx` to cover the application interface during loading.

### Code Execution
- **Start Application:**
  ```bash
  npm start
