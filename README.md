# Windy.app iOS 2026 Rewind (v4)

Static build of the New Year 2026 iOS lander, served with GitHub Pages.

Built from the `windy-rewind` project (`ng-v2-texts` branch):

```
vite build --mode tilda
node tilda/make-blocks.mjs
node tilda/make-pages.mjs   # writes dist-pages/, copied here
```

`windy-rewind-v4.js` holds the whole app, its styles and both MP4 clips; images are in `media/` and `art/`.
