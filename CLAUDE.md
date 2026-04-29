# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**厂房布置系统** (Factory Layout System) - A 3D space planning tool for heavy industry factory layouts. Built with Vue 3 + Three.js for visualizing equipment placement, zone allocation, and space utilization analysis.

## Commands

```bash
npm run dev      # Start development server
npm run build    # Build for production
npm run preview  # Preview production build
```

## Architecture

### Stack
- **Vue 3** (Composition API with `<script setup>`)
- **Three.js** r160 for 3D rendering
- **Vite** 5 for bundling
- State managed via Vue's `ref`, `provide`/`inject`, and `computed`

### Core Components

| Component | Role |
|-----------|------|
| `App.vue` | Root state management (factorySize, placedComponents, history/undo-redo, transform mode) |
| `FactoryScene.vue` | Three.js scene host - all 3D rendering, controls, raycasting, drag-drop |
| `ComponentPool.vue` | Left sidebar - displays available components to drag into scene |
| `AddComponentForm.vue` | Form to create new components with shape, size, color |
| `FactorySettings.vue` | Factory dimension inputs (width, depth, height) |
| `FactoryTemplates.vue` | Preset factory sizes and save/load layouts |

### 3D Scene Architecture (`FactoryScene.vue`)

- **Renderer**: `THREE.WebGLRenderer` with shadow maps enabled
- **Cameras**: Both `PerspectiveCamera` and `OrthographicCamera` with toggle support
- **Controls**: `OrbitControls` (camera), `TransformControls` (object manipulation)
- **Labels**: `CSS2DRenderer` + `CSS2DObject` for floating component labels
- **Meshes**: Stored in `meshes` Map keyed by component ID, synced with `placedComponents` via `watch`
- **Snapping**: `snapToGrid()` snaps to 1-unit increments; `clampPositionToFactory()` keeps objects within bounds

### State Flow

```
App.vue (state owner)
    ├── factorySize → FactoryScene.vue (creates floor/walls/grid)
    ├── placedComponents → FactoryScene.vue (creates/updates/removes meshes)
    ├── draggingComponent → FactoryScene.vue (enables drop placement)
    └── transformMode → FactoryScene.vue (controls TransformControls mode)
```

### Key Implementation Details

- **Drag-drop**: `handleDrop()` raycasts to ground plane (`THREE.Plane`) to determine placement position
- **Selection**: Raycasting on canvas click to find intersected meshes
- **Undo/Redo**: JSON snapshot history stack in App.vue (max 50 states)
- **Component aggregation**: `aggregatedComponents` computed groups identical components by shape+name+color+size key

### Shape Components

Located in `src/components/shapes/` (BoxShape, CubeShape, CylinderShape, SphereShape, ConeShape, TorusShape) - these are currently reference placeholders.

### Styling

Global styles in `src/style.css` using CSS custom properties with a dark industrial theme. Component-scoped styles use `scoped` attribute.
