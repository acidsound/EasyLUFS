# EasyLUFS Implementation Details

This document provides a comprehensive overview of the current implementation of EasyLUFS, an audio loudness normalization application using FFmpeg WASM.

## Project Overview

EasyLUFS is a single-page application that allows users to normalize audio files to a target loudness using the ITU-R BS.1770-4 standard (LUFS). The application performs a two-pass loudness normalization using FFmpeg's `loudnorm` filter.

## File Structure

```
easylufs/
├── index.html              # Main application page
├── IMPLEMENTATION.md       # This file
├── js/
│   ├── ffmpeg.js           # FFmpeg WASM UMD bundle
│   └── 814.ffmpeg.js       # FFmpeg WASM worker
├── public/
│   └── ffmpeg-core/
│       ├── ffmpeg-core.js      # FFmpeg core JavaScript
│       ├── ffmpeg-core.wasm    # FFmpeg WebAssembly binary
│       └── ffmpeg-core.worker.js # FFmpeg worker script
├── package.json            # Project dependencies and scripts
└── README.md               # Project overview and usage
```

## Core Components

### 1. index.html

This is the main application file that contains:
- UI elements for file upload, analysis, and normalization
- Canvas for waveform visualization
- Audio players for original and normalized audio
- Log display for FFmpeg operations
- Inline JavaScript that implements all functionality

### 2. FFmpeg WASM Components

The application uses FFmpeg WASM for audio processing:
- `js/ffmpeg.js`: The main FFmpeg WASM UMD bundle that provides the FFmpeg class
- `js/814.ffmpeg.js`: The worker script that runs FFmpeg operations
- `public/ffmpeg-core/`: Contains the core FFmpeg files needed for WASM execution

## Implementation Details

### 1. Initialization

The application initializes by:
1. Loading the FFmpeg WASM core when the user clicks "Load FFmpeg Core"
2. Setting up event listeners for UI elements
3. Preparing the FFmpeg instance with the required core files

```javascript
ffmpeg = new FFmpeg();
await ffmpeg.load({
  coreURL: '/public/ffmpeg-core/ffmpeg-core.js',
  wasmURL: '/public/ffmpeg-core/ffmpeg-core.wasm',
  workerURL: '/public/ffmpeg-core/ffmpeg-core.worker.js'
});
```

### 2. File Upload and Waveform Visualization

When a user selects an audio file:
1. The file is stored in `selectedFile` variable
2. The original audio is displayed in the first audio player
3. The Web Audio API is used to decode the audio and visualize the waveform on the canvas

### 3. Loudness Analysis (First Pass)

The first pass analysis:
1. Writes the uploaded file to FFmpeg's virtual file system
2. Executes FFmpeg with the loudnorm filter in analysis mode
3. Parses the JSON output containing loudness measurements

```javascript
await ffmpeg.exec([
  '-i', inName, 
  '-af', 'loudnorm=I=-14:TP=-1.0:LRA=11:print_format=json', 
  '-f', 'null', '-'
]);
```

### 4. Audio Normalization (Second Pass)

The second pass normalization:
1. Uses the measurements from the first pass
2. Applies the loudnorm filter with the measured values
3. Outputs a normalized WAV file
4. Creates a Blob from the output for playback and download

```javascript
await ffmpeg.exec([
  '-i', inName,
  '-af', `loudnorm=I=-14:TP=-1.0:LRA=11:measured_I=${p.input_i}:measured_LRA=${p.input_lra}:measured_TP=${p.input_tp}:measured_thresh=${p.input_thresh}:offset=${p.target_offset || 0}:linear=true:print_format=summary`,
  '-ar', '48000',    // Sample rate
  '-ac', '2',        // Stereo
  '-c:a', 'pcm_s16le', // WAV encoding
  outName
]);
```

## Key Features Implemented

1. **FFmpeg WASM Integration**: Successfully integrated FFmpeg WASM for client-side audio processing
2. **Two-Pass Loudness Normalization**: Implements the full ITU-R BS.1770-4 loudness normalization workflow
3. **Waveform Visualization**: Uses Web Audio API to visualize the audio waveform
4. **Audio Playback**: Provides players for both original and normalized audio
5. **File Download**: Allows downloading of the normalized audio file

## Dependencies

The project has minimal dependencies:
- `http-server`: For serving the application during development
- FFmpeg WASM: For audio processing (loaded at runtime)

## Development Workflow

To run the application:
1. Execute `npm start` to start the development server
2. Open `http://localhost:8108` in a browser
3. Load the FFmpeg core using the button
4. Upload an audio file
5. Analyze the audio
6. Normalize the audio
7. Play or download the normalized result

## Technical Notes

1. **File Handling**: Files are processed entirely in the browser using the File API and FFmpeg WASM's virtual file system
2. **Performance**: Processing happens in a web worker to prevent UI blocking
3. **Browser Compatibility**: Requires modern browsers that support WebAssembly and Web Audio API
4. **File Size**: Output is converted to WAV format which can be significantly larger than compressed formats