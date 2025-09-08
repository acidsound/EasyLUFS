# EasyLUFS

A Single Page Application for audio loudness normalization using FFmpeg WASM.

## Features

1. Upload audio files
2. Visualize audio waveform
3. Analyze audio using FFmpeg's loudnorm filter
4. Apply 2-pass loudness normalization
5. Compare original and normalized audio
6. Play and download normalized audio

## Development

To run the development server:

```bash
npm start
```

Then open http://localhost:8080 in your browser.

## Technologies Used

- HTML5, CSS3, JavaScript (ES6+)
- FFmpeg WASM for audio processing
- Web Audio API for waveform visualization

## How It Works

1. Upload an audio file
2. The app analyzes the audio using FFmpeg's loudnorm filter in two passes:
   - First pass: Measure the audio's loudness characteristics
   - Second pass: Apply normalization based on the measurements
3. Compare the original and normalized audio
4. Play or download the normalized audio

## Project Structure

The project is organized as follows:
```
easylufs/
├── package.json
├── README.md
├── .gitignore
├── index.html
├── js/
│   ├── ffmpeg.js       # FFmpeg WASM UMD bundle
│   └── 814.ffmpeg.js   # FFmpeg WASM worker
├── public/
│   └── ffmpeg-core/
│       ├── ffmpeg-core.js      # FFmpeg core JavaScript
│       ├── ffmpeg-core.wasm    # FFmpeg WebAssembly binary
│       └── ffmpeg-core.worker.js # FFmpeg worker script
└── node_modules/
```

Note: The application serves files from the root directory. FFmpeg WASM runs in a web worker and requires the core files to be accessible at runtime.

## License

MIT