# Lisbon private travel guide

Independent GitHub Pages subdirectory, using the same offline/password pattern as `budapest/`.

- `index.html`: browser-side unlock using Web Crypto.
- `data.locked.json`: complete V2 relaxed travel HTML, encrypted with AES-256-GCM (PBKDF2-SHA256, 600,000 iterations).
- `sw.js`, `manifest.webmanifest`, `icon.svg`: scoped offline web app. Only encrypted data is cached. External navigation and ticketing require internet.

The plaintext itinerary and password are not committed. V2 HTML SHA-256: 5af1d4e04482a317abc96ae6b9f90484ca57449fe3b3cc23bf1af9a4775fe3a5

V2: Friday historic center; Saturday Belém and Ajuda lunch, hotel rest, Ramiro dinner; Sunday Alfama, suckling pig lunch and airport. Existing unlock password retained. All prior pages outside `lisbon/` unchanged.
