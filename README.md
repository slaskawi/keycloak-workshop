# Keycloak Workshop (Reveal.js + AsciiDoc)

This repository contains a minimal skeleton for a Keycloak Workshop presentation built with [reveal.js](https://revealjs.com/) and authoring slides in AsciiDoc using [Asciidoctor.js](https://asciidoctor.org/docs/asciidoctor.js/).

- Theme: reveal.js "white" (light theme)
- Slides: 10 AsciiDoc files located in `slides/slide-1.adoc` .. `slides/slide-10.adoc`

## Getting Started

You do not need to install any dependencies to view the presentation. The project uses CDN links for reveal.js and Asciidoctor.js.

### Run locally

Serve the repository as a static website using any simple HTTP server, then open `index.html` in your browser.

Examples:

- Using Python 3 (built-in http.server):
  ```bash
  python3 -m http.server 8000
  # then open http://localhost:8000/ in your browser
  ```

- Using Node.js (npx http-server):
  ```bash
  npx http-server -p 8000
  # then open http://localhost:8000/
  ```

- Using Docker (nginx):
  ```bash
  docker run --rm -it -p 8000:80 -v "$PWD":/usr/share/nginx/html:ro nginx:alpine
  # then open http://localhost:8000/
  ```

### Project structure

```
.
├── index.html            # Reveal.js bootstrap + loads 10 AsciiDoc slides
├── slides/
│   ├── slide-1.adoc
│   ├── ...
│   ├── slide-10.adoc
│   └── images/          # Generated images referenced by slides (SVG)
└── README.md
```

### Editing slides

- Edit or replace files in the `slides/` directory. Each `.adoc` file is treated as one slide.
- By default the deck loads `slide-1.adoc` through `slide-10.adoc`. If you add more slides, also update the fetch loop in `index.html` accordingly.

### Notes

- Reveal.js keyboard shortcuts: use left/right arrows to navigate, press `S` for speaker notes view.
- The white theme is enabled via the standard `dist/theme/white.css` from reveal.js.
- Because slides are pulled via `fetch`, opening `index.html` directly from the filesystem may not work due to browser CORS restrictions. Use a local HTTP server as shown above.

## License

This project is provided as a minimal example/skeleton. Add a license of your choice if publishing.
