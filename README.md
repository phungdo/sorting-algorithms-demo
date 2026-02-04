# Sorting Algorithms Visualization Demo

An interactive web-based visualization tool for comparing sorting algorithms and demonstrating graph algorithms with priority queues.

![Demo Preview](https://img.shields.io/badge/demo-live-green)
![License](https://img.shields.io/badge/license-MIT-blue)

## Features

### 🏁 Sorting Race Mode
Compare **4 sorting algorithms** running simultaneously:
- **Heap Sort** - O(n log n), in-place, not stable
- **Quick Sort** - O(n log n) average, in-place, not stable  
- **Merge Sort** - O(n log n), O(n) space, stable
- **Insertion Sort** - O(n²), in-place, stable

With real-time statistics:
- Comparisons count
- Swap count
- Execution time
- Animated bar chart visualization
- **Pseudo code highlighting** synced with animations

### 🔬 Stability Proof
Visual demonstration of sorting stability with tagged elements showing why some algorithms preserve relative order and others don't.

### 🗺️ Graph Algorithms (Dijkstra's Shortest Path)
Interactive visualization demonstrating how **binary heaps power efficient pathfinding**:
- Graph with 10 nodes and 13 weighted edges
- **Priority Queue (Min-Heap)** visualization as both tree and array
- Step-by-step algorithm execution with O((V+E) log V) complexity
- Pseudo code with live line highlighting
- Path reconstruction and distance calculation

### 🌍 Bilingual Support
Full English/Vietnamese language toggle for all UI elements.

## Quick Start

### Option 1: Direct Browser (Recommended)
Simply open the HTML file in any modern web browser:

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/sorting-algorithms-demo.git
cd sorting-algorithms-demo

# Open in browser
open sorting_demo.html        # macOS
xdg-open sorting_demo.html    # Linux
start sorting_demo.html       # Windows
```

### Option 2: Local Server
For development or if you encounter CORS issues:

```bash
# Using Python
python -m http.server 8000
# Then open http://localhost:8000/sorting_demo.html

# Using Node.js
npx serve .
# Then open http://localhost:3000/sorting_demo.html
```

## Technologies Used

- **React 18** - UI framework (loaded via CDN)
- **Tailwind CSS** - Styling (loaded via CDN)
- **Babel** - JSX transformation (in-browser)
- **No build step required** - Just HTML!

## Browser Compatibility

| Browser | Supported |
|---------|-----------|
| Chrome 90+ | ✅ |
| Firefox 88+ | ✅ |
| Safari 14+ | ✅ |
| Edge 90+ | ✅ |

## Reproducibility

This project is designed to be **zero-configuration**:

1. **No dependencies to install** - All libraries loaded via CDN
2. **No build process** - Runs directly in browser
3. **Single HTML file** - Self-contained implementation
4. **Works offline** - After initial load, no network required

## Project Structure

```
sorting-algorithms-demo/
├── sorting_demo.html    # Main application (self-contained)
├── README.md           # This file
└── LICENSE            # MIT License
```

## Algorithm Complexity Reference

| Algorithm | Time (Avg) | Time (Worst) | Space | Stable |
|-----------|------------|--------------|-------|--------|
| Heap Sort | O(n log n) | O(n log n) | O(1) | ❌ |
| Quick Sort | O(n log n) | O(n²) | O(log n) | ❌ |
| Merge Sort | O(n log n) | O(n log n) | O(n) | ✅ |
| Insertion Sort | O(n²) | O(n²) | O(1) | ✅ |
| Dijkstra | O((V+E) log V) | O((V+E) log V) | O(V) | - |

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

MIT License - See [LICENSE](LICENSE) for details.

## Author

Created for educational purposes - Midterm Seminar Presentation
