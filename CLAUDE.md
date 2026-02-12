# CLAUDE.md

## Project Overview

This is the **House Organizer** support website — a static site that serves as the help center, FAQ, contact portal, and legal documentation for the House Organizer iOS app. The app helps users track household products, expiration dates, and inventory using AI recognition and voice commands.

## Repository Structure

```
house-organizer-support/
├── index.html              # Main support/help center landing page
├── faq.html                # Searchable FAQ with category filtering
├── contact.html            # Contact form and support email directory
├── privacy-policy.html     # Privacy policy (GDPR-aware)
├── terms-of-service.html   # Terms of service
└── README.md               # Setup and customization guide
```

All pages are standalone HTML files with inline CSS and JavaScript. There are no subdirectories for source code.

## Tech Stack

- **HTML5 / CSS3 / Vanilla JavaScript** — no frameworks, no libraries, no transpilation
- **Zero external dependencies** — everything uses native browser APIs
- **No build step** — files are served as-is
- **No package manager** — no `package.json`, `npm`, or similar
- **System fonts** via `-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif`

## Development

### Running Locally

Open any `.html` file directly in a browser, or use a local server:

```sh
# Python 3
python3 -m http.server 8000

# Node.js (if npx is available)
npx serve .
```

Then visit `http://localhost:8000`.

### Making Changes

Each HTML file is self-contained with its own `<style>` and `<script>` blocks. There is no shared CSS or JS file. When editing styles or scripts, changes are scoped to the individual page.

**Key conventions:**
- CSS is embedded in `<style>` tags in the `<head>` of each page
- JavaScript is embedded in `<script>` tags at the bottom of `<body>`
- Responsive breakpoint is at **768px** (mobile vs desktop)
- Layout uses CSS Grid and Flexbox
- Colors follow a purple gradient theme: primary `#667eea` to `#764ba2`

### No Build, Test, or Lint Commands

There are no build scripts, test suites, linters, or formatters configured. Validation is manual. If you need to check HTML validity, use an external tool like the [W3C Validator](https://validator.w3.org/).

## Deployment

The site is deployed via **GitHub Pages**. Pushing to the default branch automatically publishes. No CI/CD pipeline is configured.

## Code Conventions

- **Consistent branding**: All pages share the same gradient header, card-based layout, and color scheme. Maintain visual consistency when editing any page.
- **Inline everything**: Styles and scripts are inline per page, not in separate files. Keep this pattern.
- **Semantic HTML**: Use semantic elements (`<section>`, `<header>`, `<footer>`, `<nav>`) rather than generic `<div>` containers.
- **Accessibility**: Maintain high contrast, semantic structure, and keyboard navigability.
- **No tracking or cookies**: The site collects no data and includes no analytics scripts. Do not add tracking.
- **Contact emails** are placeholders in the HTML (e.g., `support@houseorganizer.app`). These are hardcoded — there is no templating system.

## Interactive Features

- **FAQ search** (`faq.html`): Real-time text filtering of Q&A items
- **Category tabs** (`faq.html`): Filter FAQs by topic (Getting Started, Features, Troubleshooting, Privacy)
- **Scroll animations**: Intersection Observer API triggers fade-in effects
- **Contact form** (`contact.html`): Subject selection dropdown, form validation, mailto-based submission
- **Smooth scrolling**: Anchor links scroll smoothly to targets

## Content Domains

The site documents these House Organizer app features:
- Product tracking and list management
- Smart expiration date alerts
- AI-powered product recognition (via OpenAI Vision API, handled by the iOS app)
- Siri voice commands
- iCloud sync
- Dark mode support

## Important Notes for AI Assistants

- There is **no backend** — this is a purely static site. Do not introduce server-side dependencies.
- There are **no tests to run**. Changes should be validated by visual inspection.
- Since styles are duplicated across files, visual changes to the shared design (header, footer, color scheme) must be applied to **all five HTML files** to maintain consistency.
- The `README.md` contains deployment and customization instructions for human maintainers. This `CLAUDE.md` is for AI assistant context.
