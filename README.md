# Ayars Rebuild — Drop Zone for Claude Design Output

This folder is where the rebuilt site code lives. Workflow:

1. Upload to **Claude Design**:
   - `../brand/brand.md` (palette, fonts, voice, photography notes)
   - `../brand/content-map.md` (which pages, what copy to keep)
   - `../assets/images/` (their actual 136 project photos)

2. Prompt Claude Design to build the home page with the style direction from `brand.md`.

3. Export the generated code into this folder. Recommended structure:

```
rebuild/
├── index.html (or app/page.tsx if Next.js)
├── pages/
│   ├── kitchen.html
│   └── portfolio.html
├── assets/
│   └── images/  ← symlink or copy from ../assets/images/
└── styles/
```

4. Deploy to Vercel preview URL → send to prospect.

## Brand quick-ref

- Primary blue: `#0071AA`
- Deep navy: `#08416F`
- Body gray: `#666666`
- Headings: `#333333`
- Font (body): Open Sans
- Font (headlines, suggested upgrade): Playfair Display

## CTAs to wire up

- Phone: `tel:856-423-7015`
- Email: `info@ayars.net`
- Form: contact page (Bathroom / Kitchen / Basement / Full Interior service picker)
