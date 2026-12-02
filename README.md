# 🏷 Morent — Car Rental Website

A responsive multi-page car rental web platform replicated from Figma using semantic HTML5 and raw CSS without JavaScript or CSS frameworks.

---

## 📌 Problem Statement

Traditional car rental agencies often rely on phone calls, spreadsheets, or fragmented booking tools that make comparing vehicles, checking daily rates, and tracking active rentals slow for customers and staff alike. Morent provides a clean, unified storefront and admin dashboard experience where users can browse vehicles by category, inspect specs and reviews, complete a structured booking checkout, and monitor fleet rental activity in one place.

---

## 🎯 Project Goals

- Replicate the Morent High Fidelity Figma design faithfully across five linked pages at mobile and desktop breakpoints
- Build the entire interface using semantic HTML5 and raw CSS (Flexbox, CSS Grid, and CSS custom properties) with zero JavaScript
- Maintain a consistent shared header, footer, and reusable `.car-card` component across all pages
- Provide accessible, labelled form controls for search, category filtering, and multi-step rental checkout
- Ensure zero horizontal scrolling across all screen sizes starting from `320px`

---

## 🛠 Tech Stack

**Frontend:**  

- HTML5 (Semantic multi-page architecture)  
- CSS3 (Raw CSS, CSS Custom Properties in `:root`, Flexbox, CSS Grid, Media Queries)  

**Typography & Design:**  

- Google Fonts (`Plus Jakarta Sans`)  
- Figma (High Fidelity design reference)  

**Build & Tooling:**  

- Vite (Multi-page dev server & static asset bundling)  
- Git & GitHub / GitHub Pages (Version control & static hosting)  

---

## 🖥 Features

- **Home (`index.html`)**:
 Dual promotional hero banners, Pick-Up / Drop-Off scheduling bar, horizontally scrollable mobile Popular Car row, Recommendation Car grid, and shared header/footer
- **Category (`category.html`)**:
 CSS-only collapsible mobile filter panel and desktop sidebar (Type, Capacity, and Price range slider) paired with a 9-car responsive catalog grid
- **Car Detail (`detail.html`)**:
 Nissan GT-R feature showcase with thumbnail gallery, detailed vehicle specifications, customer reviews section, and Recent / Recommendation car rows
- **Payment (`payment.html`)**:
 4-step checkout layout (Billing Info, Rental Info, Payment Method radio cards for Credit Card / PayPal / Bitcoin, and Confirmation checkboxes) alongside a Rental Summary card
- **Admin Dashboard (`dashboard.html`)**:
 Sidebar navigation menu, Details Rental card with route map and schedule breakdown, Top 5 Car Rental donut chart with HTML/CSS legend, and Recent Transactions list
- **Zero-JS Interactions**:
 CSS-only mobile navigation drawer (`#nav-toggle`), hover/focus header notification dropdown, and interactive favorite heart checkboxes on car cards

---

## 📷 Screenshots

Add screenshots of your desktop and mobile pages in `assets/screenshots/` and link them below:

- `![Home Page Screenshot](assets/screenshots/home.png)`
- `![Category Page Screenshot](assets/screenshots/category.png)`
- `![Car Detail Page Screenshot](assets/screenshots/detail.png)`
- `![Payment Page Screenshot](assets/screenshots/payment.png)`
- `![Dashboard Page Screenshot](assets/screenshots/dashboard.png)`

---

## ⚙ Installation & Setup

Clone the repository:

```bash
git clone https://github.com/yourusername/morent-car-rental.git
cd morent-car-rental
```

Option 1 — Open directly in your browser (static HTML/CSS):

Open `index.html` with a local static server (such as VS Code Live Server) or directly in a browser.

Option 2 — Run with Vite dev server:

```bash
npm install
npm run dev
```

Build for static deployment:

```bash
npm run build
```

---

## 🧠 Challenges Faced

- **CSS-Only Interactive Controls**: Implementing the mobile hamburger menu, collapsible category filter sidebar, and favorite heart toggles without a single line of JavaScript using hidden checkbox inputs and `:checked ~` sibling selectors.
- **Cross-Breakpoint Grid Consistency**: Matching the Figma mobile horizontal scroll behavior on Popular Cars and compact side-by-side layout on Recommendation Cars while transitioning cleanly to 2-, 3-, and 4-column CSS Grids on tablet and desktop without horizontal page overflow at `320px`.
- **Transparent Studio Car Assets**: Removing solid studio backgrounds cleanly from white and metallic car photography so vehicles blend naturally onto both blue hero banners and white cards.

---

## 📚 What I Learned

- Structuring a multi-page static website with clean semantic HTML5 (`header`, `nav`, `main`, `section`, `article`, `aside`, `footer`)
- Building scalable design tokens with CSS custom properties (`:root`) and a single shared stylesheet (`/styles/style.css`)
- Applying mobile-first CSS with `min-width` media queries (`768px` and `1024px+`) using Flexbox and CSS Grid without relying on any frameworks
- Organizing reusable component classes (`.car-card`, `.booking-card`, `.site-header`, `.site-footer`) across five distinct pages

---

## 🚀 Future Improvements

- Add interactive client-side filtering by vehicle type, seating capacity, and max daily price
- Implement live image gallery switching on `detail.html` and dynamic rental day price calculation on `payment.html`
- Connect the admin dashboard and booking forms to a backend API and database
- Add light/dark theme switching via CSS variables and `prefers-color-scheme`

---

## 👨🏽‍💻 Author

[mecalyluther64@gmail.com](mailto:mecalyluther64@gmail.com)

Junior Developer | Software Engineering

Currently improving my frontend development skills through Rebase Code Camp.

**Personal Motto:** Disability is not inability.

Based in Cameroon.

# Morent-Car-Rental
