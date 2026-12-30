# Million Wu — B2B Smart Glasses Website (Astro + Tailwind)

## Quick Start (Local)
```bash
npm install
npm run dev
```

## Deploy to Cloudflare Pages via GitHub
1. Push this repository to GitHub.
2. In Cloudflare Dashboard -> **Workers & Pages** -> **Create** -> **Pages** -> **Connect to Git**.
3. Select this repository and use:
   - Framework preset: `Astro`
   - Build command: `npm run build`
   - Build output directory: `dist`
4. Bind your custom domain (`www.millionwu.com`) under **Custom domains**.

## How to Customize
- Replace product image: `public/images/g32/hero.svg` (and update `image` in `src/data/products/g32.json`).
- Edit G32 specs: `src/data/products/g32.json`.
- Connect inquiry form: replace `YOUR_FORM_ID` in `src/components/InquiryForm.astro` with your Formspree ID.
