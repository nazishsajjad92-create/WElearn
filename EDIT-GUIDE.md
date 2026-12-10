# How to Edit & Use Your Website

You have two ready-to-use files in this folder:

1. **`index.html`** — Complete standalone website. Double-click it to preview in any browser, or upload it to any web host (Netlify, GitHub Pages, Cloudflare Pages, cPanel, etc.).
2. **`wordpress-html-only.html`** — WordPress HTML-only version. Contains no `<html>`, `<head>`, or `<body>` tags, and keeps all styles/scripts safely isolated inside `#hf-site`.

---

## 1. How to Edit Any Text (Super Simple)

Every visible heading, paragraph, button label, quote, and FAQ answer sits directly as normal plain text in the HTML.

1. Open `index.html` (or `wordpress-html-only.html`) in **Notepad**, **VS Code**, or WordPress's **Custom HTML** editor.
2. Search (`Ctrl + F`) for `EDIT:` — every customizable spot has a clear comment right above it, like:
   - `<!-- EDIT: Brand Name -->`
   - `<!-- EDIT: Hero Headline -->`
   - `<!-- EDIT: Your Email Address -->`
3. Replace the normal text between the HTML tags (for example, change `WElearn` to your own name).

---

## 2. How to Change Colors

At the top of `<style>`, find the color variables:

- In `index.html`: `:root { --accent: #6ee7ff; --accent-2: #8b7bff; --warm: #ffb088; }`
- In `wordpress-html-only.html`: `#hf-site { --hf-accent: #6ee7ff; --hf-accent-2: #8b7bff; --hf-warm: #ffb088; }`

Swap those hex codes with your own brand colors and every glow, button, and accent updates automatically.

---

## 3. How to Paste into WordPress

1. In WordPress, create or edit a **Page**.
2. Add a **Custom HTML** block (or in Elementor, drag in an **HTML** widget).
3. Copy the entire contents of `wordpress-html-only.html` and paste it inside.
4. *(Tip)* If your WordPress theme shows a narrow box around the page, choose **Full Width** or **Canvas / Blank** under Page Attributes / Template in the right sidebar so the site stretches edge-to-edge cleanly.

---

## 4. Connecting the Contact Form

By default, submitting the contact form shows a friendly confirmation message in the browser. To receive real emails:

- **Option A (Easiest for static HTML & WordPress):** Sign up for a free form endpoint like Formspree, then update the `<form>` tag:
  ```html
  <form class="contact-form" id="contact-form" action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
  ```
- **Option B:** Keep the direct `mailto:` link right next to the form updated with your real email address.
