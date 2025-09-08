# UI Enhancement Plan for EasyLUFS

This document outlines a plan to enhance the user interface of EasyLUFS using modern UI frameworks like Tailwind CSS and shadcn/ui.

## Current State Analysis

The current implementation uses a basic HTML structure with minimal inline CSS:
- Simple sans-serif font
- Basic button styling
- Canvas for waveform visualization
- Audio players with default browser controls
- A log display area with a dark background

## Enhancement Goals

1. Modern, responsive design using Tailwind CSS
2. Improved user experience with better visual feedback
3. Consistent styling across all components
4. Better organization of UI elements
5. Enhanced visual appeal while maintaining functionality

## Implementation Plan

### Phase 1: Setup Tailwind CSS

1. Install Tailwind CSS as a development dependency:
   ```bash
   npm install -D tailwindcss
   npx tailwindcss init
   ```

2. Configure `tailwind.config.js`:
   ```js
   /** @type {import('tailwindcss').Config} */
   module.exports = {
     content: ["./*.html", "./js/*.js"],
     theme: {
       extend: {},
     },
     plugins: [],
   }
   ```

3. Create a CSS file (`src/style.css`) and add Tailwind directives:
   ```css
   @tailwind base;
   @tailwind components;
   @tailwind utilities;
   ```

4. Build the CSS:
   ```bash
   npx tailwindcss -i ./src/style.css -o ./dist/style.css --watch
   ```

5. Link the generated CSS file in `index.html`:
   ```html
   <link href="./dist/style.css" rel="stylesheet">
   ```

### Phase 2: Refactor HTML Structure

1. Restructure the HTML with semantic elements and Tailwind classes
2. Replace inline styles with Tailwind classes
3. Organize UI components into logical sections:
   - Header/Title section
   - File upload and core loading section
   - Audio analysis and normalization controls
   - Waveform visualization area
   - Audio players section
   - Log display section

### Phase 3: Add shadcn/ui Components (Optional)

While shadcn/ui requires a React environment, we can implement similar components using Tailwind CSS:

1. Create custom styled buttons with hover/focus states
2. Implement a progress indicator for FFmpeg operations
3. Create a more visually appealing log display
4. Add toast notifications for user feedback
5. Implement a file drop zone for better UX

### Phase 4: Responsive Design

1. Ensure the application works well on different screen sizes
2. Make the waveform visualization responsive
3. Adjust layout for mobile devices

## Proposed UI Structure

```
+-------------------------------------------------------+
| EasyLUFS - Audio Loudness Normalization               |
+-------------------------------------------------------+
| [File Upload Area]                                    |
| [Drag & Drop Zone] or [File Browser Button]           |
+-------------------------------------------------------+
| [Load FFmpeg Core Button]                             |
+-------------------------------------------------------+
| [Audio Visualization]                                 |
| (Waveform Display)                                    |
+-------------------------------------------------------+
| [Analysis Controls]        | [Normalization Controls] |
| [Analyze Button]           | [Normalize Button]       |
+-------------------------------------------------------+
| [Original Audio Player]    | [Normalized Audio Player]|
+-------------------------------------------------------+
| [Download Normalized File Button]                     |
+-------------------------------------------------------+
| [Operation Logs]                                      |
| (Scrollable area with status messages)                |
+-------------------------------------------------------+
```

## Implementation Steps

1. Set up Tailwind CSS build process
2. Create a basic color scheme and typography
3. Redesign the header/title section
4. Improve the file upload experience
5. Enhance the FFmpeg core loading button
6. Restyle the analysis and normalization buttons
7. Improve the waveform visualization container
8. Enhance the audio players with custom controls (if needed)
9. Redesign the log display area
10. Add responsive behavior for different screen sizes
11. Add visual feedback for loading/processing states
12. Implement a cohesive design language throughout

## Technical Considerations

1. Since the project is currently a plain HTML/JS application, we'll focus on Tailwind CSS rather than shadcn/ui which requires React
2. We'll need to set up a build process for Tailwind CSS
3. The existing JavaScript functionality should remain unchanged
4. We'll need to ensure the FFmpeg WASM integration continues to work properly
5. Consider adding dark mode support for better user experience

## Dependencies to Add

```json
{
  "devDependencies": {
    "tailwindcss": "^3.3.0"
  }
}
```

## Files to Modify

1. `index.html` - Restructure and add Tailwind classes
2. `package.json` - Add Tailwind CSS and build scripts
3. Create `tailwind.config.js` - Tailwind configuration
4. Create `src/style.css` - Tailwind directives
5. Create `dist/style.css` - Generated CSS (via build process)

## Expected Improvements

1. Modern, clean aesthetic
2. Better visual hierarchy
3. Improved user feedback during operations
4. Responsive design for various screen sizes
5. Consistent styling across all components
6. Enhanced usability with clearer visual cues