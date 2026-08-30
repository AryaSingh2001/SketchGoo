# SketchGoo

2D Drawing Tool  A lightweight web-based 2D drawing tool built using the native HTML5 Canvas 2D API.  The application allows users to draw Lines, Rectangles, and Circles, 
view live dimensions while drawing, select and move existing shapes, delete shapes, and export drawings as JSON.
Features

Core Features

Line Tool
Draw lines by clicking and dragging.
Displays the current line length while drawing.

Rectangle Tool
Draw rectangles by clicking and dragging.
Displays the current width × height while drawing.
Supports drawing in any direction.

Circle Tool
Draw circles by clicking and dragging.
Displays the current radius while drawing.

Select / Move
Select an existing shape.
Selected shapes are visually highlighted with a bounding box.
Drag selected shapes to reposition them.

Delete
Delete the currently selected shape.
Supports both the Delete/Backspace keys and the Delete button.

JSON Export
Export the current drawing as a JSON file.
Exported data contains the shape type and geometry.

Additional Features

The following optional features from the assignment are also implemented:

PNG image export
JSON import
Undo / Redo
Persistent dimension labels
Keyboard shortcuts
Coordinate display
Configurable stroke color
Configurable stroke width
Responsive layout
Canvas grid
Keyboard Shortcuts

Key	Action
1	Line tool
2	Rectangle tool
3	Circle tool
4	Select tool

Delete / Backspace	Delete selected shape
Ctrl + Z	Undo
Ctrl + Y	Redo

Technology
HTML5
CSS3
Vanilla JavaScript
HTML5 Canvas 2D API

No external drawing or canvas libraries are used.

The drawing surface is implemented directly using the native Canvas 2D context, as required by the assignment.

How to Run

No build process or package installation is required.

Option 1 — Open directly

Open the HTML file in a modern web browser.


Shapes are stored as JavaScript objects in a shapes array.

Each shape contains its type and the geometry required to render it.

Examples:

{
  "type": "line",
  "x1": 40,
  "y1": 60,
  "x2": 220,
  "y2": 140
}
{
  "type": "rect",
  "x": 80,
  "y": 200,
  "width": 150,
  "height": 90
}
{
  "type": "circle",
  "cx": 400,
  "cy": 150,
  "r": 60
}
Coordinate Handling

Mouse coordinates are converted from browser/client coordinates into canvas coordinates using the canvas bounding rectangle and scale factors.
This keeps drawing and interaction coordinates accurate even when the canvas is displayed at a different CSS size.

Rendering

Rendering is handled through a central render() function.

The renderer:

Clears the canvas.
Draws the grid.
Draws all completed shapes.
Draws the current live shape preview.
Draws live or persistent dimension labels.
Updates selection information and shape count.
Geometry

Line length is calculated using Euclidean distance:

length = √((x2 - x1)² + (y2 - y1)²)

Circle radius is calculated as the distance between the center and the current cursor position.

Rectangle dimensions are calculated from the horizontal and vertical cursor displacement. Negative dimensions are normalized when the user draws from right-to-left or bottom-to-top.

Selection and Hit Testing

Each shape type has its own hit-testing logic.

Lines use the shortest distance from the cursor to the line segment.
Rectangles use their bounding area.
Circles use the distance from the cursor to the circle center.

Shapes are checked from the topmost shape backwards so that the most recently drawn overlapping shape can be selected first.

Undo / Redo

A history stack stores snapshots of the shape state.

Undo and Redo restore previous snapshots while resetting transient selection and drawing state.

JSON Format

Exported drawings use the following structure:

{
  "shapes": [
    {
      "type": "line",
      "x1": 40,
      "y1": 60,
      "x2": 220,
      "y2": 140,
      "strokeColor": "#222222",
      "lineWidth": 2
    },
    {
      "type": "rect",
      "x": 80,
      "y": 200,
      "width": 150,
      "height": 90,
      "strokeColor": "#222222",
      "lineWidth": 2
    },
    {
      "type": "circle",
      "cx": 400,
      "cy": 150,
      "r": 60,
      "strokeColor": "#222222",
      "lineWidth": 2
    }
  ]
}

Dimension labels are presentation data and are not included in JSON exports.

Known Limitations
Shapes are limited to Lines, Rectangles, and Circles.
There is currently no snapping to grid or existing shape endpoints.
Pan and zoom are not implemented.
The canvas uses pixel-based/arbitrary units rather than real-world units.
There is no multi-selection or group transformation.
Undo/Redo history is limited to a fixed number of states.
What I Would Improve With More Time

With additional time, I would consider adding:

Grid and endpoint snapping for more precise drawing.
Pan and zoom for larger drawings.
More robust automated geometry and interaction tests.
Resize handles for editing an existing shape rather than only moving it.
Multi-selection and group movement.
Improved touch/pointer support for tablets and touch devices.
A more structured TypeScript implementation as the application grows.
Assignment Notes

This project was implemented within the intended scope of the assignment.

The primary focus was correctness of drawing, coordinate handling, geometry calculations, selection/movement, deletion, and JSON export rather than adding unnecessary UI complexity.

License

This project was created as part of a frontend coding assignment.
