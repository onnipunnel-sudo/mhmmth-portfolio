# MHMMTH Portfolio

A single-file portfolio website for **MHMMTH** (web developer services), deployed on Vercel.

## Live Site

🔗 [https://www.mhmmth.xyz](https://www.mhmmth.xyz) (also available at [mhmmth-xyz.vercel.app](https://mhmmth-xyz.vercel.app))

## Project Overview

MHMMTH is a freelance web developer portfolio offering website development services in Sri Lanka. The site showcases services, portfolio projects, pricing packages, an interactive brief builder, and contact information.

### Features

- **Dark theme** with mint accent colour (obsidian background, mint highlights)
- **Responsive design** using Tailwind CSS utility classes
- **Interactive Brief Builder** – lets visitors configure their project needs and generates a WhatsApp message
- **Portfolio showcase** with filterable project cards (ONE LOVE, KitKat 3D, STRIDE X)
- **Pricing section** with three tiers: Starter (Rs. 7,000), Business (Rs. 10,000), Store/Custom (Rs. 15,000)
- **FAQ accordion** with toggle interactions
- **WhatsApp integration** for contact and brief submissions
- **SEO optimised** with structured data (Organization, Person, Website schemas), canonical URLs, Open Graph tags, and Twitter cards

## Architecture

### Single-File Design

The entire website lives in a single `index.html` file (~3.2 MB). This file contains:

- All HTML markup
- Inline CSS (Tailwind CSS via CDN)
- Inline JavaScript for interactions (brief builder, FAQ toggles, portfolio filters, form handling)
- Inline base64-encoded images and assets (this is the primary cause of the large file size)

### Supporting Files

| File | Purpose |
|------|---------|
| `index.html` | Main website (single-file architecture) |
| `og-image.jpg` | Open Graph social sharing image |
| `robots.txt` | Search engine crawler instructions |
| `sitemap.xml` | XML sitemap for search engines |

### Deployment

- **Platform**: Vercel
- **Domain**: mhmmth.xyz (canonical: www.mhmmth.xyz)
- **Build**: No build step required – serves `index.html` directly

## Repository Structure

```
mhmmth-portfolio/
├── index.html          # Main website (3.2 MB, single-file)
├── og-image.jpg        # OG image for social sharing
├── robots.txt          # Crawler directives
└── sitemap.xml         # XML sitemap
```

## Development

### No Build Process

There is no build step, package manager, or framework. The site is a static HTML file served directly. To make changes:

1. Edit `index.html` locally
2. Test in a browser
3. Commit and push – Vercel auto-deploys from `main`

### Branch Strategy

- `main` – production branch (auto-deploys to Vercel)
- Feature branches for improvements (e.g., `feat/mhmmth-quality-upgrade`)

## Quality Improvements Roadmap

The following improvements have been identified for this project. Items marked ✅ are implemented; items marked ⬜ require local development tools due to file size constraints.

### Performance

- ✅ Add `og-image.jpg` for social sharing previews
- ⬜ **Extract inline base64 assets** – The 3.2 MB file size is primarily due to embedded base64 images. Extracting these to separate files and using `loading="lazy"` would dramatically improve initial page load. **Requires local editing** (file too large for GitHub web editor).
- ⬜ **Add resource hints** – `preconnect`, `dns-prefetch` for external resources (Tailwind CDN, fonts)
- ⬜ **Minify HTML/CSS/JS** – Consider adding a minification step

### Accessibility

- ✅ Semantic HTML structure with proper heading hierarchy
- ⬜ **Add skip-to-content link** for keyboard navigation
- ⬜ **Verify ARIA labels** on all interactive elements (FAQ toggles, brief builder, portfolio filters)
- ⬜ **Test colour contrast** ratios for accessibility compliance (WCAG 2.1 AA)
- ⬜ **Add focus indicators** for keyboard navigation
- ⬜ **Test with screen readers** (NVDA, VoiceOver)

### SEO & Metadata

- ✅ Canonical URL set to `https://www.mhmmth.xyz/`
- ✅ Open Graph tags configured
- ✅ Twitter Card meta tags
- ✅ Structured data (JSON-LD): Organization, Person, Website schemas
- ✅ `robots.txt` and `sitemap.xml` present
- ⬜ **Add `lang` attribute** to HTML element if missing
- ⬜ **Add meta description** if not already present
- ⬜ **Verify structured data** with Google's Rich Results Test

### Responsive Design

- ✅ Mobile-first Tailwind CSS approach
- ⬜ **Test on multiple devices** – phone, tablet, desktop
- ⬜ **Verify touch targets** are at least 44×44px on mobile
- ⬜ **Test landscape orientation** on mobile devices

### Maintainability

- ✅ README.md with project documentation
- ✅ robots.txt and sitemap.xml for SEO
- ⬜ **Split index.html** into separate CSS/JS/image files once base64 assets are extracted
- ⬜ **Add .editorconfig** for consistent formatting
- ⬜ **Add .gitattributes** for line ending consistency
- ⬜ **Consider adding a simple build script** (e.g., shell script to minify and validate)

### Content & Brand

- ✅ Preserves MHMMTH branding, colours, and voice
- ✅ All pricing, links, and contact details maintained
- ✅ Portfolio projects accurately represented
- ⬜ **Review copy** for clarity and consistency
- ⬜ **Verify all external links** are working

## Contact

- **WhatsApp**: [0786840655](https://wa.me/94786840655)
- **Email**: postmaster@mhmmth.xyz
- **Website**: [https://www.mhmmth.xyz](https://www.mhmmth.xyz)

## License

Proprietary – All rights reserved by MHMMTH.
