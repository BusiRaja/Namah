# Namah Fashion — Home page (Next.js 15)

Static home page recreated from the reference video.

## Run
npm install
npm run dev      # http://localhost:3000

## Structure
- app/page.tsx            — section order
- lib/data.ts             — ALL content: brand, nav, products, prices, copy
- components/             — Header, Hero (lineup carousel), FabricMarquee, ShopByLine,
                            ThreeActs (sticky scroll), ProductRail, Lookbook ("In this set"), Promise, Footer
- public/images/*.svg     — placeholder outfit illustrations

## Swapping in real photos
Drop cut-out PNGs/JPGs into public/images and change the `img()` helper in lib/data.ts
(e.g. return `/images/${name}.png`). Transparent-background PNGs look best in the
hero lineup, Three Acts and Lookbook sections.
