# Mopplo

Personal site for [mopplo.com](https://mopplo.com), built with Astro.

## Development

```bash
npm install
npm run dev
```

Use `npm run build` to create the production output in `dist/`.

## Publishing on Cloudflare Pages

1. Connect this repository in Cloudflare Pages.
2. Set build command to `npm run build` and output directory to `dist`.
3. Add `mopplo.com` as the custom domain in Pages, then create the DNS record Cloudflare requests.
4. Add `www.mopplo.com` and configure a Cloudflare Redirect Rule from `www.mopplo.com/*` to `https://mopplo.com/$1` with status 301.

## Updating public links

Edit `src/config/site.ts`. The current public profiles are X (`@mopplolabs`), GitHub, and email; any empty profile link stays hidden from the page.
