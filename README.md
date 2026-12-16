# Zenith Neural-Insight

A browser-based HUD experiment that combines face/iris tracking with speech signals in a physics-style interface.

**Live demo:** https://zenith-neural-insight.vercel.app/

> The demo asks for camera and microphone permission when you start the analysis. Use a desktop browser for the best experience.

## Features

- Face mesh and iris overlay using MediaPipe FaceMesh (loaded from CDN)
- Eye-contact and gaze indicators from facial landmarks
- Filler-word detection using the Web Speech API where the browser supports it
- Live HUD metrics and stability charts (React + Recharts)
- Hidden "Zenith Mode": type `zenith` anywhere in the app to toggle the physics layer
- Session report after stopping an analysis

## How to use

1. Open the live demo.
2. Click **START ANALYSIS** and allow camera/microphone access.
3. Watch the HUD overlay and metrics update in real time.
4. Type `zenith` to toggle Zenith Mode.
5. Stop the session to see the report.

## Tech stack

- React 19 + TypeScript + Vite
- Tailwind CSS (CDN)
- MediaPipe FaceMesh, Camera Utils and Drawing Utils (CDN)
- Web Speech API (browser dependent)
- Recharts, Lucide icons

## Run locally

```bash
npm install
npm run dev
```

If you use the Gemini-powered features, copy `.env.example` to `.env.local` and set your own `GEMINI_API_KEY`.

Then open the local URL Vite prints. For a production build:

```bash
npm run build
npm run preview
```

## Privacy

Camera and microphone access is requested by the browser only after you start the analysis, and the face-tracking runs in the browser via MediaPipe. Review the code before using it with sensitive data, and note that some dependencies may contact external services depending on how you deploy it.

## License

MIT. See [LICENSE](LICENSE).

Developed by Touseef Panjtan (Orewa_Zenith).
