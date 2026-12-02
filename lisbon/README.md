# Lisbon private travel guide

Independent GitHub Pages subdirectory, using the same offline/password pattern as `budapest/`.

- `index.html`: browser-side unlock using Web Crypto.
- `data.locked.json`: complete original travel HTML, encrypted with AES-256-GCM (PBKDF2-SHA256, 600,000 iterations).
- `sw.js`, `manifest.webmanifest`, `icon.svg`: scoped offline web app. Only encrypted data is cached. External navigation and ticketing require internet.

The plaintext itinerary and password are not committed. Original HTML SHA-256: 9ecf4e266bc55c69e2986edb670f10a99f06c12649bd634c219812dc3a097dda
