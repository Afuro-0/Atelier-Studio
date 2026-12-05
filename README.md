# Atelier Studio v1.5.0

A modern drawing application for creating, editing, and exporting digital artwork.

![Atelier Studio interface](atelier-studio-ui.png)

## Features

### 1. Drawing Tools

- **Pen:** Crisp, anti-aliased lines.
- **Marker:** Wide, semi-transparent strokes.
- **Blur:** Softens painted areas.
- **Smudge:** Drags existing paint along with the stroke.
- **Eraser:** Removes paint from the active layer.
- **Paint Bucket:** Smoothly fills areas without halos around line edges. Supports active-layer-only or all-layers filling.
- **Shapes:** Square, Triangle, Circle and Line. Supports filled or outlined shapes. Hold Shift for perfect proportions or 45° lines.
- **Text:** Add canvas text with Sans, Serif, Mono and Handwritten fonts, plus Bold and Italic.
- **Grab:** Drag to move everything on the active layer, such as a pasted image.
- **Crop:**  **Rectangle** and **Lasso**. Cuts out the selection and switches to Grab so you can move it right away. Resize with the corners, **Enter** to place, **Esc** to put it back. 

### 2. Brush Size

- Adjustable size from 1–100 px.
- Presets: 2, 8, 18, 36 and 60 px.
- Live brush preview and canvas size indicator.
- Use `[` and `]` to adjust brush size.
- Tool-specific size headings.
- Automatically hidden for the Paint Bucket.

### 3. Color & Appearance
- **Square color picker**: pick any color visually and it saves itself to your swatches.
- Seven preset colors: Black, White, Blue, Green, Purple, Red and Yellow.
- HEX input supporting `#RGB` and `#RRGGBB`.
- Live HEX validation and copy button.
- **Saved Swatches:** Automatically saves the seven most recent custom colors between launches.
- Triple-click swatches to lock or unlock permanent positions.
- Brightness adjustment: -100 to +100.
- Opacity adjustment: 1–100%.
- Individual Reset buttons for brightness and opacity.

### 4. Layers

- Starts with one layer.
- Maximum of 10 layers.
- Add and delete layers.
- Merge the active layer into any selected layer.
- Drag and drop to reorder layers.
- Individual layer opacity controls.

### 5. Image Import

- Paste images using `Ctrl + V`.
- Drag and drop image files into the application.
- Imported images float before placement.
- Drag to move and resize using corner handles.
- `Enter` to place or `Esc` to cancel.
- Placed images automatically become their own layers.

### 6. Tabs & File Management

- Up to 8 tabs.
- Independent layers and undo history per tab.
- Double-click tabs to rename.
- Export artwork to PNG.
- Export filename automatically becomes the tab name.

### 7. Safety & Unsaved Changes

- Unsaved tabs display a `•` indicator.
- Unsaved tab closure prompts: Cancel, Close Without Saving or Save.
- Closing the application checks for unsaved tabs.
- Settings allow either warning to be disabled after displaying a risk warning.

### 8. History & Keyboard Shortcuts

- Undo and Redo with 30 history steps per tab.
- `Ctrl + Z` — Undo.
- `Ctrl + Y` — Redo.
- Layer operations are included in undo history:
  - Add
  - Delete
  - Merge
  - Reorder
  - Opacity changes

**Tool Shortcuts**

| Key | Tool |
|---|---|
| P | Pen |
| M | Marker |
| B | Blur |
| S | Smudge |
| E | Eraser |
| F | Paint Bucket |
| H | Shapes |
| T | Text |
| G | Grab |
| C | Crop |

### 9. General Application

- Dark-themed interface.
- 1100 × 720 px canvas.
- Clear button affects the active layer only.
- **Zoom and pan**: up to 800%, with Ctrl + scroll, a zoom bar and Space-drag panning

## Download

Download the latest Windows installer from the **Releases** section of this GitHub repository.

1. Open the latest release.
2. Under **Assets**, select `AtelierStudio-Setup.exe`.
3. Open the downloaded installer and follow its instructions.

See the release notes for details about each version.

## Feedback & Feature Suggestions

Have an idea for a feature, improvement, or future update? Suggestions and feedback are welcome. Please use the repository's Issues page to share your ideas.

Suggestions may be considered for future releases, but implementation is not guaranteed.

## License

Atelier Studio is free to use for personal and commercial purposes. Content you create with the application belongs to you, and you may use, publish, distribute, or sell that content.

See the [LICENSE](LICENSE) file for the full terms.

> Windows may show a "Windows protected your PC" warning because the app is not code-signed yet. Click **More info**, then **Run anyway**.
