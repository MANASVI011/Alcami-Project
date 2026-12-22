# Alcami Elements

Alcami Elements is a responsive, static product-marketing and e-commerce landing page for an adaptogen beverage. It presents the product, its ingredients, product options, benefits, testimonials, FAQs, and newsletter sign-up sections.

## Live site

[View Alcami Elements on Vercel](https://alcami-project-iota.vercel.app)

The site is deployed on Vercel from the `main` branch.

## Features

- Product-focused landing page with responsive navigation, hero, product details, guarantee and certification sections.
- Ingredient showcase that links to a separate ingredient-information page (`1.html`).
- Product-image carousel with arrows, dots, and automatic rotation.
- Flavor and purchase-option selectors. The Add to Cart button displays a demo confirmation; it does not create an order.
- Scroll-triggered animations, parallax and image effects, and animated statistic counters.
- Testimonial carousel, product videos, and an expandable FAQ accordion.
- Newsletter forms that display a demo confirmation; they do not send or store email addresses.
- Responsive layouts styled for desktop, tablet, and mobile screen sizes.

## Technologies

### Core

- **HTML5** — page structure and content.
- **CSS3** — responsive layouts, styling, and animations.
- **Vanilla JavaScript** — carousel controls, toggles, demo form/cart feedback, and visual effects.

### External libraries

- **AOS (Animate On Scroll)** — scroll-triggered entrance animations, loaded from unpkg.
- **Font Awesome 6.4.0** — interface icons, loaded from cdnjs.

### Hosting and assets

- **Vercel** — static site hosting and deployment connected to the GitHub repository.
- Local image assets in PNG and SVG formats, plus WebM video files.

There is no frontend framework, package manager/build step, backend, database, authentication, payment processor, or real e-commerce/newsletter service in this repository. The CSS references NewRailAlphabet OTF font files, but those files are not currently included, so browsers may use the declared Arial fallback.

## Project files

```text
.
├── index.html       # Main landing page
├── 1.html           # Ingredient information page
├── styles.css       # Main styles and responsive layouts
├── script.js        # Client-side interactions
├── images/          # Product imagery, icons, and video assets
├── images1/         # Ingredient-page imagery
└── README.md
```

## Run locally

No dependencies or build tools are required. Clone the repository and open `index.html` in a browser:

```bash
git clone https://github.com/MANASVI011/Alcami-Project.git
cd Alcami-Project
```

Alternatively, serve the repository root with any static HTTP server and open its local URL. The external AOS and Font Awesome assets require an internet connection.

## Deployment

The Vercel project is linked to this GitHub repository, with `main` configured as its production branch. Pushes to the connected branch can trigger Vercel deployments.
