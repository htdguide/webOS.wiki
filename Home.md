# React Desktop Environment Wiki

Welcome to the **React Desktop Environment**! This project brings a desktop-like experience into your web browser using React, WebAssembly, and modern web technologies.

[Visit the Website](https://htdguide.com)

---

## **Key Features**

- **Interactive React Interface**  
  A modern and intuitive UI with draggable, resizable windows, dynamic wallpapers, and desktop icons.

- **WebAssembly Integration**  
  Efficiently integrates C++ code using WebAssembly for high-performance applications like sorting visualizers.

- **Optimized Desktop Experience**  
  Smooth animations, real-time responsiveness, and adaptable design for various devices.

- **Dynamic Wallpaper Support**  
  Supports video and static wallpapers with fallback mechanisms.

- **Scalable Component Design**  
  Modular structure allows easy addition of new applications and features.

---

## **Technologies Used**

| **Category**          | **Technologies**             |
|-----------------------|------------------------------|
| **Frontend**          | React, JavaScript            |
| **Graphics**          | WebAssembly, C++ (Raylib)    |
| **Build Tools**       | Makefile, Emscripten         |
| **Deployment**        | Docker                        |

---

## **Application Flow**

1. **Initialization:** The application initializes with a loading screen (`main.jsx`).
2. **Wallpaper Display:** The `Wallpaper.jsx` component sets the desktop background.
3. **Icon Rendering:** The `Desktop.jsx` component uses `IconsList.jsx` to position icons.
4. **User Interaction:** Icons support click, double-click, and drag interactions.
5. **Application Management:** `App.jsx` dynamically loads components for open applications.

---

## **Extending the Application**

- Add new applications by adding entries to `IconsList.jsx`.
- Adjust desktop icon behavior via `IconInteractions.jsx`.
- Customize the appearance using `Wallpaper.jsx`.

This project demonstrates the capabilities of a desktop-like environment in a web browser with a clean, modular codebase and efficient performance.
