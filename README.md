# DPI Enhancer

**Upscale and sharpen a photo in your browser, then download it. Nothing is uploaded.**

Choose an image or take one with your camera, pick a target size and a look, and save the result as a JPEG.

<p align="center"><img src="docs/screenshot.png" width="420" alt="DPI Enhancer with the Clarity look at 300 DPI applied to a small cartoon frog icon"></p>

<p align="center"><sub>A 160-pixel image after Clarity at 300 DPI. The looks change color as well as sharpness.</sub></p>

## Quick start

You need Node 18 or newer.

```bash
git clone https://github.com/brendan-in-tech/dpi_enhancer.git
cd dpi_enhancer
npm ci
npm run dev
```

Open <http://localhost:5173>.

## What it does

| Setting | Options |
|---|---|
| **Size** | 72 (original), 150, 300 or 600 DPI |
| **Look** | Balanced, Clarity, HDR or AI Enhance |
| **Source** | Image file, or the camera after you allow it |
| **Result** | JPEG at 95% quality |

Each look is a fixed mix of brightness, contrast, sharpening, deblurring and noise reduction.

## Known limits

- **It scales pixels.** The picture is enlarged by the chosen DPI divided by 72, so 300 makes each side about 4.2 times longer. The file's DPI tag is not changed.
- **"AI Enhance" is not AI.** It is the strongest preset of the same filters.
- **Large images are slow.** Every filter runs in JavaScript on the page. 600 DPI makes an image about 69 times larger in pixels, which can freeze the tab.

## How it works

Everything is in [`src/App.tsx`](src/App.tsx): the image is drawn on a canvas, cleaned up with a median filter, sharpened with an unsharp mask, adjusted, and exported.

Built with React 18, TypeScript, Vite and Tailwind CSS.

## Commands

| Command | Does |
|---|---|
| `npm run dev` | Start the development server |
| `npm run build` | Build to `dist/` |
| `npm run preview` | Serve the build |
| `npm run lint` | Run ESLint (one unused import is reported today) |

## License

No license has been chosen yet.
