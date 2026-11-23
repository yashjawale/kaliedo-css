<img src="assets/icon.svg" width="64" height="64" alt="">

# kaliedo-css

Created in [T3 Code](https://t3.codes).

## Sass

The Sass source is `scss/kaleidoscope.scss`; `kaleidoscope.css` is the generated stylesheet linked by `index.html`.

```sh
npm install
npm run build:css
```

Use `npm run watch:css` to rebuild the CSS as you edit the Sass source.

Run `npm run dev` to start the local Vite server and Sass watcher together.
Open the URL printed by Vite (usually `http://localhost:5173`) to view the demo;
HTML changes reload automatically and Sass changes rebuild and hot-reload the CSS.
