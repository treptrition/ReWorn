# RE:WORN — Curated Online Thrift Store

> *"Good clothes deserve another story."*

**RE:WORN** is an interactive, single-file editorial thrift storefront combining high-fashion presentation with modern e-commerce UX. It highlights curated second-hand clothing, vintage archive finds, streetwear, denim, luxury tailoring, and accessories across 28 unique pieces.

## Highlights

- **4 Dynamic Editorial Themes:** Opens on **Streetwear** by default and smoothly morphs colors, typography accents, oversized background titles, and floating accessories across **Streetwear**, **Vintage**, **Denim**, and **Luxury Finds**.
- **Interactive 3D Garment Showcase:** Drag to rotate, toggle Auto-Orbit, zoom, reset angles, and switch between 3D mannequin views and studio front photos on flagship pieces.
- **28 Curated Finds:** Studio photography and transparent-cutout lookbooks presented on soft editorial pedestals with drop shadows across outerwear, knitwear, shirts, denim, footwear, and accessories.
- **Full Storefront Prototype UX:** Live search, collection and category filters, horizontal archive carousel, product quick-view modal, wishlist drawer, shopping bag drawer with quantity controls and INR subtotal, newsletter validation, and a local profile/order preview—persisted in `localStorage`.
- **Responsive Across Devices:** Tuned for desktop, laptop, tablet, and mobile viewports with safe-area support and reduced-motion friendly animations.

## Tech Stack

- **Storefront:** Pure HTML5, CSS3, and vanilla JavaScript in a single self-contained `index.html`
- **Motion & 3D:** GSAP 3.12.2, ScrollTrigger, CSS 3D parallax/drag transforms, and optional `<model-viewer>` support
- **Build & Dev Tooling:** Vite (copies `src/assets/` and `public/assets/aistudio/` into `dist/` on build)

## Local Development

```bash
npm install
npm run dev
```

Build for production:

```bash
npm run build
npm run preview
```

## Deploying to Vercel

1. Import this GitHub repository in Vercel.
2. Select the **Vite** framework preset.
3. Use:
   - **Build Command:** `npm run build`
   - **Output Directory:** `dist`

## Notes

This is a front-end storefront prototype. Shopping bag items, wishlist saves, newsletter confirmation, profile preferences, and sample orders are stored locally in the browser (`localStorage`) with no live backend or payment processing.
