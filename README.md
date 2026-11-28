# Vaani — improved hackathon prototype

## Run
With Docker Desktop running:
```bash
docker compose up --build
```
Open http://localhost:3000. Stop with Ctrl+C, then `docker compose down`.

Without Docker: `python -m http.server 3000`, then open http://localhost:3000.

## Improvements
- MediaPipe live hand landmarks with a geometry-based classifier for a few broad hand shapes and frame smoothing.
- More detailed procedural 3D human-like character with palms, thumbs and individually modelled finger segments.
- Language-specific speech selection for English (India), Hindi, Tamil and Telugu. The app selects an installed matching voice when available and reports when one is missing.
- Slower speech rate for Tamil and Telugu to improve intelligibility.

## Accuracy limitations
This is not a validated Indian Sign Language translator. Camera detection recognises a few broad hand shapes only; the phrase mappings are demo shortcuts, not ISL vocabulary. Natural ISL includes movement, orientation, two-hand signs, facial expression and grammar. Reliable recognition needs a properly labelled dataset, a trained sequence model and evaluation with fluent ISL signers.

The 3D character has visible fingers and illustrative arm/hand movements, but the clips are not certified ISL signs. They must be replaced or validated with animations created with fluent ISL signers.

Pronunciation depends on voices installed in the browser/operating system. The app prefers an exact locale voice (en-IN, hi-IN, ta-IN, te-IN) and warns when unavailable. It cannot guarantee identical pronunciation on every device. Test all four languages on the actual demo laptop; if a suitable Tamil or Telugu voice is unavailable, install a supported high-quality voice or use a reviewed recorded audio clip for the demo.

## Requirements
- Current Chrome or Edge recommended.
- Internet connection required for MediaPipe and Three.js CDN assets.
- Camera/microphone permissions require localhost or HTTPS.
- Speech recognition support varies by browser.

## Files
`index.html`, `Dockerfile`, `docker-compose.yml`, `README.md`, `.env.example`.
