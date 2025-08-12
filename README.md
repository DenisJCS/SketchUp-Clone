# SketchUp Clone

A modern web-based 3D modeling application that replicates SketchUp's interface and core functionality. Built with React, TypeScript, and Three.js.

## Features

### 🛠️ Modeling Tools
- **Select Tool**: Click to select objects in the 3D scene
- **Line Tool**: Draw lines by clicking and dragging
- **Rectangle Tool**: Create rectangular shapes
- **Circle Tool**: Draw circular shapes
- **Polygon Tool**: Create polygonal shapes
- **Push/Pull Tool**: Extrude faces to create 3D objects
- **Move Tool**: Move objects around the scene
- **Rotate Tool**: Rotate objects
- **Scale Tool**: Scale objects uniformly

### 🎮 Navigation Tools
- **Orbit Tool**: Rotate the camera around the scene
- **Pan Tool**: Move the camera view
- **Zoom Tool**: Zoom in and out of the scene

### 🎨 Materials & Styling
- **Material Browser**: 12 predefined materials including wood, metal, glass, plastic, stone, brick, concrete, grass, water, fabric, and leather
- **Color Selection**: Visual material picker with color previews
- **Object Selection**: Click objects to select them with visual feedback

### 📁 Layer Management
- **Layer System**: Create, delete, and manage layers
- **Visibility Control**: Toggle layer visibility on/off
- **Lock Control**: Lock layers to prevent accidental modifications
- **Layer Colors**: Each layer has a unique color identifier

### 🖥️ Interface
- **SketchUp-like Layout**: Familiar toolbar, panels, and viewport arrangement
- **Responsive Design**: Modern, clean interface that adapts to different screen sizes
- **Status Bar**: Real-time information about tools, objects, and scene status
- **3D Grid**: Visual reference grid for accurate modeling
- **Coordinate Axes**: X, Y, Z axis indicators

## Getting Started

### Prerequisites
- Node.js (version 16 or higher)
- npm or yarn package manager

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd sketchup-clone
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm run dev
```

4. Open your browser and navigate to `http://localhost:3000`

### Building for Production

```bash
npm run build
npm run preview
```

## Usage

### Basic Modeling Workflow

1. **Select a Tool**: Choose a modeling tool from the toolbar (e.g., Rectangle, Circle, Line)
2. **Draw in 3D Space**: Click and drag in the viewport to create shapes
3. **Apply Materials**: Select a material from the Materials panel and click on objects to apply
4. **Manage Layers**: Use the Layers panel to organize your model
5. **Navigate**: Use Orbit, Pan, and Zoom tools to move around your 3D scene

### Tool Descriptions

- **Select**: Default tool for selecting and interacting with objects
- **Line**: Draw straight lines between two points
- **Rectangle**: Create rectangular shapes by defining opposite corners
- **Circle**: Draw circles by defining center and radius
- **Push/Pull**: Extrude 2D shapes into 3D objects
- **Move**: Reposition objects in 3D space
- **Rotate**: Rotate objects around their center
- **Scale**: Uniformly scale objects

### Keyboard Shortcuts

- **Spacebar**: Switch to Select tool
- **L**: Switch to Line tool
- **R**: Switch to Rectangle tool
- **C**: Switch to Circle tool
- **M**: Switch to Move tool
- **Delete**: Remove selected objects

## Technology Stack

- **Frontend**: React 18 with TypeScript
- **3D Graphics**: Three.js with React Three Fiber
- **State Management**: Zustand
- **Build Tool**: Vite
- **Styling**: CSS with CSS Variables
- **Icons**: Lucide React

## Project Structure

```
src/
├── components/          # React components
│   ├── Toolbar.tsx     # Main toolbar with tools
│   ├── Viewport.tsx    # 3D viewport and canvas
│   ├── MaterialsPanel.tsx # Material browser
│   ├── LayersPanel.tsx # Layer management
│   ├── SceneObjects.tsx # 3D object rendering
│   └── StatusBar.tsx   # Status information
├── stores/             # State management
│   ├── toolStore.ts    # Active tool state
│   └── sceneStore.ts   # 3D scene objects
├── App.tsx             # Main application component
├── main.tsx            # Application entry point
└── index.css           # Global styles
```

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## Future Enhancements

- [ ] Advanced modeling tools (loft, sweep, boolean operations)
- [ ] Texture mapping and UV editing
- [ ] Component library and reuse
- [ ] Import/export functionality (SKP, OBJ, STL)
- [ ] Undo/redo system
- [ ] Measurement tools
- [ ] Animation and keyframes
- [ ] Rendering and lighting improvements
- [ ] Collaboration features
- [ ] Plugin system

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Acknowledgments

- Inspired by SketchUp's intuitive 3D modeling interface
- Built with modern web technologies for accessibility and performance
- Special thanks to the Three.js and React Three Fiber communities 