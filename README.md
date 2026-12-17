# Lacen

Turn a picture of lace into a 3D-printable STL.

Drop in a lace pattern or photograph, tune how the threads are isolated, cleaned, repaired and traced, preview the extruded result in 3D, and download an STL (plus the SVG and the settings used). Designed for printing lace directly onto tulle: pause the print halfway, lay the tulle over it, resume.

Everything runs in the browser. There is no server and nothing is uploaded.

## Run it

Open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server 8000
# then open http://localhost:8000
```

Three.js, JSZip and the fonts load from public CDNs, so the page needs an internet connection the first time it opens.

## Pipeline

1. **Isolate**: clean patterns are thresholded (Otsu or manual); photographs use ridge detection with optional outline, background-color and flat-area removal.
2. **Clean**: despeckle, close gaps, drop small islands, fill small holes.
3. **Repair**: mirror, radial or translational repeats of the pattern are aligned patch by patch and used only to bridge breaks in threads. A minimum thread width in mm keeps fine mesh printable.
4. **Trace**: marching squares, Douglas–Peucker simplification, Chaikin smoothing, even-odd hole nesting.
5. **Extrude**: the vectors are rasterized onto the print grid and built into a watertight extrusion, exported as binary STL.

## Files

- `index.html`: the whole app (markup, styles, image-processing core and UI script).
- `.nojekyll`: lets GitHub Pages serve the file as is.

## License

MIT
