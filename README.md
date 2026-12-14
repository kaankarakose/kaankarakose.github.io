# kaankarakose.github.io

Personal homepage. Plain HTML and CSS, no build step, served by GitHub Pages
(`.nojekyll` turns off Jekyll).

- `index.html`: homepage with the rotating 3D head (`files/3d/pp.glb`, shown with
  [`<model-viewer>`](https://modelviewer.dev); `images/pp.png` is the still image shown while it loads)
- `cv/index.html`: CV
- `style.css`: all styling

Preview locally:

```sh
python3 -m http.server 8000
# open http://localhost:8000
```
