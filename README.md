# Shared stylesheet inlined twice on a prerendered page

Minimal reproduction for an Astro bug: with `build.inlineStylesheets: "always"` and
`@astrojs/cloudflare` (`prerenderEnvironment: "node"`), a prerendered page that imports the same
stylesheet as an on-demand page gets that stylesheet twice in its `<style>` tag.

```sh
npm install
npm run build
```

Then open `.cloudflare/output/v1/workers/default/assets/index.html`: the `<style>` tag holds
`src/styles/global.css` twice, once as built by the prerender environment and once as built by the
SSR environment.

Started in `astro@7.1.4`; `astro@7.1.3` inlines it once.
