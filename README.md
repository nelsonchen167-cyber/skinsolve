# SkinSolve

**SkinSolve** is a concern-first skincare discovery platform, routine builder, and educational storefront built as a zero-dependency, single-file web application.

Rather than organizing products solely by brand, SkinSolve helps users navigate skincare through **12 skin concerns**, **19 plain-language ingredient guides**, an interactive **2-minute skin quiz**, and a **routine builder with built-in active-ingredient conflict detection**.

---

## Key Features

- **Concern-First Shopping & Guides:** Dedicated educational hubs for 12 concerns (*Acne & Breakouts, Dark Spots, Dryness, Redness & Sensitivity, Uneven Texture, Fine Lines, Dark Circles, Dullness, Post-Blemish Marks, Oily Skin, Body Skin,* and *Lip Care*) complete with sample routines and safety guidance.
- **Multi-Faceted Product Catalog:** Browse 100+ products across clinical, drugstore, K-Beauty, J-Beauty, and C-Beauty brands. Filter by concern, skin type, product category, brand, active ingredient, price ceiling, and preference flags (*Fragrance-Free, Vegan, Cruelty-Free, In Stock*).
- **2-Minute Skin Profile Quiz:** A 7-question preference flow that builds a personalized starter routine, explains why each product matches the user's answers, and exports directly into the cart or routine builder.
- **Interactive Routine Builder & Conflict Checker:**
  - Assemble Morning, Evening, and Optional skincare steps.
  - **Beginner Mode:** Encourages introducing one active ingredient at a time.
  - **Automated Conflict Alerts:** Warns users when pairing retinoids with exfoliating acids or benzoyl peroxide in the same evening, stacking multiple exfoliants, or using actives without morning sunscreen.
  - Save, load, and manage multiple custom routines locally.
- **Ingredient Encyclopedia:** Plain-language breakdowns of 19 cosmetic ingredients explaining what they do, how to spot them on INCI labels, and usage considerations.
- **Wishlist, Bag & Affiliate Routing:** Client-side cart and wishlist persisted via `localStorage`, connecting users directly to authorized partner retailers with customizable UTM/affiliate query parameters.
- **Accessible & Zero-Dependency:** Built with semantic HTML, ARIA live regions/dialogs, keyboard focus traps, reduced-motion support, and inline SVG packshots with image fallbacks.

---

## Tech Stack

- **Frontend:** Vanilla HTML5, CSS3 (Custom Properties, Grid/Flexbox, Scroll-Driven Animations), ES6+ JavaScript
- **Routing & State:** Hash-based SPA router (`#shop`, `#concern-<id>`, `#product-<id>`, `#quiz`, `#routine`) backed by `localStorage`
- **Dependencies:** None (runs directly in any modern browser without a build step)

---

## Getting Started

Because SkinSolve is packaged as a single self-contained `index.html` file, no package manager or bundler is required:

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/your-username/skinsolve.git](https://github.com/your-username/skinsolve.git)
   cd skinsolve
