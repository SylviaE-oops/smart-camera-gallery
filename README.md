# smart-camera-gallery

Embedded digital camera system using ESP32-CAM with LCD preview and a full-stack web application for photo upload, storage, and client galleries.

## Repository Structure

```
smart-camera-gallery/
├── firmware/          # ESP32-CAM firmware (Arduino / PlatformIO)
│   ├── src/           # Main source files
│   ├── include/       # Header files
│   └── lib/           # Local libraries
├── backend/           # Server-side application (Node.js)
│   ├── src/
│   │   ├── controllers/  # Route handler logic
│   │   ├── models/       # Database models
│   │   ├── routes/       # API route definitions
│   │   ├── middleware/   # Express middleware
│   │   └── utils/        # Shared utility functions
│   ├── config/        # App configuration
│   └── tests/         # Backend tests
├── frontend/          # Client-side web application
│   ├── public/        # Static assets
│   ├── src/
│   │   ├── components/  # Reusable UI components
│   │   ├── pages/       # Page-level components
│   │   ├── assets/      # Images and icons
│   │   └── styles/      # Global CSS/SCSS
│   └── tests/         # Frontend tests
└── docs/              # Architecture, API reference, and hardware guides
```
