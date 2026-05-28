HomeScape 3D 🏠✨

HomeScape 3D is a modern, high-fidelity web-based architectural platform that empowers users to design, visualize, and walk through their dream homes in real-time. Built entirely on top of high-performance WebGL graphics, the platform features a comprehensive design toolkit ranging from structural drafting to parametric interior decoration and custom material mapping.

🌟 Key Features

📐 1. Multi-Mode Camera System

2D Blueprint View: Seamlessly switch to an orthographic top-down drafting mode. Ideal for precise coordinate snapping, wall drawing, and clean structural alignments.

3D Orbit View: Rotate, pan, and zoom around your architectural space with smooth, physics-damped orbit controls.

First-Person FPP Walkthrough: Immerse yourself in your layout with realistic physics. Walk around your home using W, A, S, D, sprint with Shift, and jump with Space. Complete with realistic walking head-bobs and automated wall-collision detection.

🏗️ 2. Architectural Drafting & Structural Tools

Interactive Wall Drawing: Click and drag to construct solid physical walls anywhere on the grid.

Automatic Room Generator: Input custom width and length parameters to snap clean four-walled structures together instantly.

Curved Walls (Wall Bending): Select any wall and adjust its real-time quadratic Bézier curvature slider to create rounded partitions, accent alcoves, or helical layouts.

Multi-Floor Slab Generator: Click a button to automatically fit concrete structural roofs over your walls, paving the way for vertical, multi-floor architecture.

🛋️ 3. Smart Searchable Design Catalog

Browse through categorized modern interior props including Living Room, Bedroom, Gaming Setup, Kitchen, Bathroom, Lighting, and Doors & Windows.

Drag-and-Drop Placement: Grab assets directly from the sidebar and drop them anywhere onto the coordinate canvas or structural roofs.

🎨 4. Design & Material Engine (Advanced Customization)

Dual-Channel Color Mapping: Independently configure Primary and Secondary/Accent colors for multi-part objects (e.g., bed frame vs. sheets, window frame vs. glass pane).

Physical Parameter Sliders: Finely tune physical attributes:

Roughness: Control matte finishes versus high-gloss ceramic reflections.

Metallicity: Apply metallic/chrome finishes to support structures and railings.

Transmission (Opacity): Adjust glass window transparencies dynamically.

Emissive Glow: Turn up RGB / Neon light intensities for gaming setups and LED fixtures.

Procedural Canvas Textures: Instantly generate and map premium patterns in real-time, including:

Italian Veined Alabaster Marble

Organic Linear Wood Grain

Stucco Speckled Concrete

Symmetrical Subway Tiles

Diamond Imperial Wallpaper

Design Utilities:

Integrated Color Eye-Dropper to capture colors from selected items.

Copy / Paste Material Style to instantly sync visual traits across items.

Random Luxury Palette Generator to quickly match design schemes.

Global Target Scope: Bulk-apply style changes to all walls or all items belonging to a matching category with a single click.

📊 5. Financial Estimate & Blueprint PDF Exports

Real-time Cost Tracker: Instantly calculates estimated construction budgets dynamically based on individual surface areas, active materials, and furniture units.

Export Blueprint PDF: Generates clean, coordinate-mapped, grid-overlayed 2D vector blueprints complete with cost reports, which can be downloaded instantly.

🛠️ Technology Stack

Core Engine: HTML5 Canvas & Three.js (WebGL)

Interactions & Camera: Three.js OrbitControls, Pointer Lock API (FPP Walkthrough)

Animations: GSAP (GreenSock Animation Platform) for fluid camera transitions

Styling: Tailwind CSS & FontAwesome Icons

Blueprint Compilation: html2pdf.js

🚀 Getting Started

Since HomeScape 3D is engineered as a zero-dependency, serverless single-file web app, starting up is incredibly fast:

Download/Clone the Source: Save index.html locally on your computer.

Open in Browser: Double-click index.html to launch it immediately in modern web browsers (Chrome, Edge, Safari, or Firefox).

(Optional) Host it statically on GitHub Pages, Vercel, or Netlify with a single click.

🎮 Controls & Shortcuts

Hotkey / Control

Action

Scope / Mode

Double Tap (Object)

Select Object & Open Properties / Appearance Panel

2D / 3D Design Mode

Double Tap (Floor)

Select Ground Floor Area for Painting & Texturing

2D / 3D Design Mode

Drag & Drop

Position object accurately on grid

2D / 3D Design Mode

R

Rotate selected object by $45^\circ$

2D / 3D Design Mode

F

Auto-Fix Alignment (Snaps elements to the grid and aligns rotations to nearest $90^\circ$)

2D / 3D Design Mode

Delete / Backspace

Permanently delete selected object

2D / 3D Design Mode

Ctrl + E

Hard-Reset Camera (Emergency fallback recovery if camera gets stuck)

Universal

W, A, S, D

Walk around your structural layout

Walkthrough Mode

Shift (Hold)

Sprint booster

Walkthrough Mode

Space

Jump physics

Walkthrough Mode

ESC

Exit Walkthrough and return to designer dashboard

Walkthrough Mode

💾 Local Storage Schema

The project uses standard web local storage keys to store designs locally on your browser:

hs_user: Active session username.

hs_projects: Array containing walls, furniture assets, structural coordinates, customized materials, and timestamp histories.

hs_recent_colors: Array containing recently picked color hex codes in the Material Editor.
