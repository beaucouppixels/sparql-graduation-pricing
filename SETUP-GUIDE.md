# Sparql Photography — Website Setup Guide

## Architecture

```
sparqlphotography.com / www    → GitHub Pages (main site)
pricing.sparqlphotography.com  → GitHub Pages (this repo - pricing pages)
gallery.sparqlphotography.com  → SmugMug
```

## Pages Structure

| Page | File | Purpose |
|------|------|---------|
| Home | `home.html` | Main landing page, services overview, gallery preview |
| About | `about.html` | Photographer bio and credentials |
| Pricing Hub | `index.html` | Pricing overview with links to session types |
| Graduation | `graduation.html` | Graduation session pricing details |
| Seniors | `seniors.html` | Senior portrait pricing details |
| Headshots | `headshots.html` | Professional headshot pricing details |
| Contact | `contact.html` | Booking form and contact info |

## SmugMug Integration

### Custom Theme
Apply `smugmug-luxury-theme.css` (or the minified `smugmug-compact.css`) to your SmugMug site via:
1. SmugMug → Customize → Design → Advanced → CSS
2. Paste the contents of the CSS file

This ensures your SmugMug gallery matches the dark + gold luxury aesthetic of the main site.

### DNS Setup for SmugMug
1. In your domain registrar, add a CNAME record:
   - **Host:** `gallery`
   - **Value:** `domains.smugmug.com`
2. In SmugMug → Account Settings → Site:
   - Set custom domain to `gallery.sparqlphotography.com`
3. Wait for DNS propagation (can take up to 48 hours)

### Embedding SmugMug on GitHub Pages
In `home.html`, replace the gallery placeholder divs with either:

**Option A: Direct image links**
```html
<a href="https://gallery.sparqlphotography.com/GalleryName">
  <img src="https://photos.smugmug.com/photos/i-XXXXXXX/0/L/i-XXXXXXX-L.jpg" alt="..." />
</a>
```

**Option B: SmugMug iframe embed**
```html
<iframe src="https://gallery.sparqlphotography.com/frame/slideshow?..." 
        width="100%" height="500" frameborder="0"></iframe>
```

## GitHub Pages Setup

### For the main site (if using a separate repo)
1. Create a new repo (e.g., `sparqlphotography.com`)
2. Copy the page files there
3. In Settings → Pages, set source to main branch
4. Add a CNAME file containing `www.sparqlphotography.com`

### For the current pricing subdomain
Already configured via the `CNAME` file pointing to `pricing.sparqlphotography.com`.

## Contact Form Options

The current `contact.html` uses a basic `mailto:` action. For a better experience on a static site, consider:

1. **Formspree** (free tier) — change form action to `https://formspree.io/f/YOUR_ID`
2. **Netlify Forms** — if you ever move hosting to Netlify
3. **Google Forms embed** — embed a styled Google Form

## Customization Checklist

- [ ] Replace gallery placeholder images with actual SmugMug photo URLs
- [ ] Replace portrait placeholder in `about.html` with your photo
- [ ] Update email address in `contact.html` if different
- [ ] Update Instagram handle
- [ ] Update "Based In" location
- [ ] Set up form handler (Formspree recommended for static sites)
- [ ] Configure DNS records for `gallery.sparqlphotography.com`
- [ ] Apply SmugMug CSS theme
