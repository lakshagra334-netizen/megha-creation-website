# Megha Creation — Website

This repository contains a simple, responsive static website for Megha Creation (Instagram: @megha_creation_8). It includes pages: Home, Products, About, Contact/Order.

## What’s included
- index.html — landing page with featured products and Instagram preview
- products.html — full product gallery
- about.html — about & how-to-order
- contact.html — order form + WhatsApp quick-order
- css/styles.css — site styles
- js/main.js — product data, modal, WhatsApp links
- images/ — folder for product and hero images (add your images here)

## Quick setup (local)
1. Clone the repo:
   - git clone https://github.com/<your-username>/<your-repo>.git
2. Add your images to the `images/` folder. Ensure names match those referenced in `js/main.js` or update the `PRODUCTS` array.
3. Edit `js/main.js`:
   - Set `WHATSAPP_NUMBER` to your number in international format (e.g. `919876543210`).
   - Edit product list, prices, descriptions as needed.
4. Open `index.html` in your browser to preview.

## How customers order (two options built-in)
1. WhatsApp quick-order:
   - The Order buttons open WhatsApp with a prefilled message (customer can edit and send).
   - Set `WHATSAPP_NUMBER` in `js/main.js` to your business number.
2. Contact form:
   - The contact form currently posts to Formspree (`action="https://formspree.io/f/yourFormID"`).
   - Replace `yourFormID` with your Formspree endpoint, or configure Netlify Forms, or implement your backend.

## Deploy to GitHub Pages (free)
1. Create a new GitHub repository and push your files.
   - git init
   - git add .
   - git commit -m "Initial site"
   - git branch -M main
   - git remote add origin https://github.com/<your-username>/<your-repo>.git
   - git push -u origin main
2. In GitHub, go to Settings → Pages and set Source to `main` branch → `/ (root)` and save.
3. After a minute, your site will be live at:
   - `https://<your-username>.github.io/<your-repo>/`
4. Share that URL on Instagram bio, stories, and posts.

## Deploy to Netlify or Vercel (supports forms & previews)
- Netlify: drag & drop the repo or link your GitHub account. Netlify also supports serverless functions and form handling.
- Vercel: connect repo, deploy (for static site it works out of the box).

## Tips for Instagram & ordering
- Add the website link to your Instagram bio.
- Add a call-to-action in posts and stories: "Link in bio to order".
- For faster orders, use WhatsApp Business: you can set up quick replies and catalogs.
- Use Instagram Shopping or a Google Sheet + Zapier/Make to automate order records if needed.

## Customization checklist
- Replace sample images in `images/` with real product photos.
- Update product data in `js/main.js` (names, prices, descriptions).
- Update WhatsApp number in `js/main.js`.
- Replace Formspree endpoint with your endpoint or add Netlify form attributes.
- Optionally: add Google Analytics, a payments integration, or a small backend to manage orders.

## Next steps (recommended)
1. Replace placeholders with real images and product details.
2. Set up Formspree/Netlify forms or connect a WhatsApp Business account.
3. Deploy to GitHub Pages and add link to Instagram bio.
4. Monitor incoming orders and respond via WhatsApp/DM.

If you want, I can:
- Prepare a GitHub repository with these files (I can show the exact git commands).
- Adjust the design (colors, fonts) to better match your Instagram branding.
- Add a simple admin Google Sheet integration to capture form submissions automatically.
