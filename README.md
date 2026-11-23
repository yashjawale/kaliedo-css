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

## Variations

The Sass source groups reusable facet, glass-surface, and linear-pattern styles
into mixins. Radial is the default; add one modifier class to the `.kaleidoscope`
element to try a linear variation:

```html
<div class="kaleidoscope kaleidoscope--vertical"></div>
<div class="kaleidoscope kaleidoscope--horizontal"></div>
<div class="kaleidoscope kaleidoscope--slanted"></div>
<div class="kaleidoscope kaleidoscope--horizontal kaleidoscope--mirrored">
  <div class="kaleidoscope__mirror" aria-hidden="true"></div>
</div>
```

Linear variations need no facet children. Radial instances use `.kaleidoscope__facet`
children; the demo in `index.html` shows the required 12 slices. All instances
share the single SVG filter definition and can be sized independently with
`--kaleido-section-height`. Add `kaleidoscope--mirrored` and its
`.kaleidoscope__mirror` child to alternate mirrored and unmirrored stripes. The
demo includes headings and mirrored examples for each direction.
Add further directions to `$linear-variations` in `scss/kaleidoscope.scss`.
