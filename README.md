# Personal Site — README
## File Structure

```
personal-site/
├── index.html        ← Home page
├── about.html        ← About me page
├── work.html         ← Flexible section: portfolio grid OR blog index
├── css/
│   └── style.css     ← All styles (design tokens at the top)
├── images/           ← Drop your images here
│   ├── profile.jpg
│   ├── project-1.jpg
│   └── ...
└── README.md         ← This file
```

---

## Quick-start checklist

1. **Replace `[Your Name]`** in all three HTML files — search for it, it appears in `<title>`, headings, footer, and nav.
2. **Replace `[YN]`** (the nav logo initials) with your own initials in all three files.
3. **Add your email** — search for `you@example.com` and replace it.
4. **Swap images** — put your photos in `images/` and update the `src=""` attributes.
5. **Update social links** in the footer `<ul class="footer-links">`.

---

## Swapping text or images

### Change any text
Open the relevant `.html` file in any text editor. The content is plain HTML —
find the text you want to change and edit it directly. Save the file and refresh
your browser.

### Replace an image
1. Drop your new image into `images/`.
2. In the HTML, find the `<img src="images/OLD-NAME.jpg" ...>` tag.
3. Change `src="images/OLD-NAME.jpg"` to `src="images/YOUR-NEW-FILE.jpg"`.
4. Update the `alt="..."` attribute to describe what the image shows.

---

## Changing the accent colour

Open `css/style.css` and look for the `:root` block at the very top.
Change `--accent: #2E6DA4;` to any hex value you like.
Everything — nav underlines, button backgrounds, tags, icons — updates automatically.

---

## Adding a new project card

Open `work.html` and find the comment that says:
```html
<!-- HOW TO ADD A NEW CARD -->
```
Copy the `<li class="project-card">` block immediately above it,
paste it after the comment, and fill in your details.

---

## Switching work.html between Portfolio Grid and Blog Index

The page supports two layouts. By default it shows a **portfolio grid**.

**To switch to a blog index:**
1. Delete (or wrap in `<!-- ... -->`) the entire `MODE A: PORTFOLIO GRID` section.
2. Find the `MODE B: BLOG INDEX` block — it is currently wrapped in a comment.
3. Remove the opening `<!--` and closing `-->` comment markers around it.

Both layouts share the same CSS; no style changes are needed.

---

## Adding a new page

1. Duplicate `about.html` and rename it (e.g. `contact.html`).
2. Update the `<title>`, `<meta name="description">`, and `<h1>`.
3. Set `aria-current="page"` on the new page's nav `<a>` tag (and remove it from the others).
4. Add a nav link in all three existing pages:
   ```html
   <li><a href="contact.html">Contact</a></li>
   ```
5. Write your content inside `<main id="main">`.

The header, footer, nav, and all visual styles are inherited automatically.

---

## Cross-browser support

Tested layouts use:
- CSS custom properties (variables) — supported in all modern browsers
- CSS Grid with `auto-fill` — Chrome, Firefox, Safari, Edge (all current)
- `clamp()` for fluid type — Chrome 79+, Firefox 75+, Safari 13.1+, Edge 79+
- No JavaScript except the one-line copyright year updater

For older browsers, the layout falls back gracefully to single-column stacking.

---

## Fonts

Google Fonts loads `DM Serif Display` (headings) and `Inter` (body) via a `<link>`
in each page's `<head>`. To use self-hosted fonts instead:
1. Download the font files from [Google Fonts](https://fonts.google.com).
2. Place them in a `fonts/` folder.
3. Replace the Google Fonts `<link>` with `@font-face` rules in `style.css`.
