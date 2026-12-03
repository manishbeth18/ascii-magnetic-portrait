# ASCII Magnetic Portrait

### Turning photographs into interactive typographic art.

An experimental browser-based creative tool that transforms photographs into high-density ASCII portraits using real-time image processing, HTML Canvas rendering, and interactive magnetic particle physics.

Move your cursor across the portrait and watch thousands of characters respond to your movement, scatter, and return to their original positions.

<p align="center">
  <img src="assets/preview.png" alt="ASCII Magnetic Portrait Preview" width="100%">
</p>

<p align="center">
  <b>Interactive. Generative. Magnetic.</b>
</p>

---

## Overview

ASCII Magnetic Portrait explores the intersection of image processing, generative art, and interactive physics.

Instead of displaying a photograph using conventional pixels, the application reconstructs its visual information using ASCII characters.

Each character represents a portion of the original image based on its brightness and tonal information.

The resulting portrait becomes an interactive particle field that responds to cursor movement in real time.

## Features

- **Image-to-ASCII Conversion:** Transform uploaded photographs into detailed typographic portraits.
- **High-Density Rendering:** Use fine character spacing to preserve facial details and image structure.
- **Magnetic Interaction:** Characters respond to cursor proximity through a particle-based repulsion effect.
- **Spring-Back Physics:** Displaced characters smoothly return to their original positions.
- **Real-Time Canvas Rendering:** Render and animate characters using the HTML Canvas API.
- **Customisation Controls:** Adjust available rendering and interaction parameters.
- **Image Export:** Export the generated artwork as a PNG.
- **Responsive Experience:** Designed to work across desktop and mobile browsers.

## How It Works

The application follows a simple image-processing and animation pipeline.

### 1. Image Processing

The uploaded photograph is loaded into the browser and analysed at the pixel level.

### 2. Grayscale Conversion

Pixel brightness is calculated and converted into grayscale intensity values.

### 3. ASCII Mapping

Brightness values are mapped to characters with different visual densities.

### 4. Canvas Rendering

The characters are positioned and rendered onto an HTML Canvas to reconstruct the photograph.

### 5. Magnetic Particle Physics

Each character maintains an original position. Cursor proximity introduces a repulsion force, while spring-based movement brings displaced characters back towards their original positions.

### 6. Continuous Animation

The rendering loop updates particle positions and redraws the canvas to produce the interactive experience.

## Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Application structure |
| CSS3 | Visual design and animations |
| JavaScript | Image processing and interaction logic |
| HTML Canvas API | ASCII character rendering |
| Canvas Image Processing | Pixel sampling and brightness analysis |
| RequestAnimationFrame | Continuous animation |

## Getting Started

### Prerequisites

- A modern web browser.
- Visual Studio Code (recommended).
- Live Server extension (recommended).

### Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/ascii-magnetic-portrait.git
```

Navigate into the project directory:

```bash
cd ascii-magnetic-portrait
```

Open the folder in Visual Studio Code:

```bash
code .
```

Launch `index.html` using Live Server.

Alternatively, open `index.html` directly in a modern browser.

## How to Use

1. Open the application.
2. Upload a photograph.
3. Allow the image to be processed into ASCII characters.
4. Move your cursor across the portrait.
5. Experiment with the available controls.
6. Export your generated artwork.

## Project Highlights

This project demonstrates practical applications of:

- Image processing.
- Pixel-level brightness analysis.
- Procedural character mapping.
- Particle-based animation.
- Interactive physics simulations.
- Real-time browser rendering.
- Creative frontend engineering.

## Future Improvements

- Three-dimensional ASCII rendering.
- Advanced particle attraction and repulsion.
- Multiple ASCII character palettes.
- Improved adaptive image processing.
- Video-to-ASCII conversion.
- Advanced lighting and depth effects.
- Additional export formats.

## Contributing

Contributions, suggestions, and creative experiments are welcome.

Feel free to fork the repository and submit a pull request.

---

<p align="center">
  Built with curiosity, code, and a little bit of physics.
</p>
