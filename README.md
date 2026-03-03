# Leopold Cafe & Bar - Static Website

One-page, mobile-first static site for **Leopold Cafe & Bar** (Colaba, Mumbai), built with semantic HTML5, CSS3, and Bootstrap 5.

## Project Structure

```text
leopold/
|- index.html
|- css/
|  |- style.css
|- images/
|  |- LeopoldCafe_gobeirne.jpg
|  |- logoleo.png
|  |- WhatsApp Image ... (gallery/about assets)
```

## Run Locally

No build step is required.

1. Open `index.html` directly in your browser.
2. For best local preview with relative paths, run a static server if needed:
   - `python -m http.server 8000`
   - Open `http://localhost:8000`

## Replace Contact Info and Hours

Edit these sections in `index.html`:

1. `#hours` section:
   - Opening hours table row
   - Phone links (`tel:`)
   - Email links (`mailto:`)
   - Address text
2. JSON-LD block in `<head>`:
   - `telephone`
   - `email`
   - `address`
   - `openingHoursSpecification`

## Replace Google Maps Embed

In `index.html`, find the map `<iframe>` under `#hours` and replace `src`:

```html
src="https://www.google.com/maps?q=18.922795,72.831633&z=17&output=embed"
```

Use your preferred Google Maps embed URL (or place ID URL) for production.

## Make the Form Functional

The current form is intentionally non-functional. You can connect it quickly using either option below.

### Option 1: Formspree

1. Create a Formspree form endpoint.
2. Update the `<form>` tag in `index.html`:

```html
<form action="https://formspree.io/f/your-id" method="POST">
```

3. Keep all current `name` fields (`name`, `contact`, `date`, `time`, `guests`, `message`) so payload keys stay consistent.

### Option 2: Netlify Forms

1. Update the `<form>` tag:

```html
<form name="reservation" method="POST" data-netlify="true">
  <input type="hidden" name="form-name" value="reservation">
```

2. Deploy to Netlify and verify submissions in the Netlify dashboard.

## Deployment Hints

### Netlify

1. Push this folder to a Git repo.
2. Import the repo in Netlify.
3. Build command: none
4. Publish directory: project root (`/`)

### Vercel

1. Import the repo in Vercel.
2. Framework preset: `Other`
3. Output directory: project root (`/`)

## Notes

- Keep image filenames stable unless you update paths in `index.html`.
- Gallery images use `loading="lazy"` and fixed `width`/`height` attributes for better performance and layout stability.
- `index.html` includes a simple sitemap comment for section anchors.
