# Shooting Game

A simple Raiden-like bullet hell shooting game, migrated from C++ OpenGL to Vue.js and Three.js.

## Description

This is a vertical scrolling shooter game where you control a plane at the bottom of the screen. Use your mouse to move the plane and shoot bullets to destroy incoming enemies.

## Technology Stack

- **Vue.js 3** - Progressive JavaScript framework for building user interfaces
- **Three.js** - JavaScript 3D library for WebGL rendering
- **Vite** - Fast build tool and development server

## Original Implementation

Originally developed by Chai Yi in C++ using OpenGL (GLUT). The original C++ source code is preserved in `plane_main.cpp`.

## Features

- Mouse-controlled player plane
- Bullet shooting system with cooldown
- Enemy spawning system
- Collision detection
- Score tracking
- Responsive design

## Installation

1. Install dependencies:
```bash
npm install
```

2. Run the development server:
```bash
npm run dev
```

3. Open your browser and navigate to `http://localhost:3000`

## How to Play

- **Move**: Move your mouse to control the plane position
- **Shoot**: Hold left mouse button to fire bullets
- **Pause**: Press ESC to stop shooting

## Game Mechanics

- Destroy enemies to earn points (10 points per enemy)
- Enemies spawn randomly at the top and move downward
- Maximum of 5 enemies can be on screen at once
- Bullets automatically fire when holding down the mouse button
- Collision between bullets and enemies destroys both

## Build for Production

```bash
npm run build
```

The built files will be in the `dist` directory.

## Project Structure

```
shooting/
├── public/           # Static assets (images)
├── src/
│   ├── App.vue      # Main game component
│   └── main.js      # Vue app entry point
├── index.html       # HTML entry point
├── package.json     # Dependencies and scripts
├── vite.config.js   # Vite configuration
└── plane_main.cpp   # Original C++ implementation (reference)
```

## Note on Images

The game uses the original BMP image files. For better web performance, consider converting them to PNG format:

```bash
# If you have ImageMagick installed
convert plane.bmp plane.png
convert enemy.bmp enemy.png
convert bullet.bmp bullet.png
```

Then update the texture paths in `src/App.vue` from `.bmp` to `.png`.

## License

Developed by Chai Yi.
Migrated to Vue.js and Three.js.
