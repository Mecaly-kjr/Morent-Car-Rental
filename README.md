# 🏷 Morent — Car Rental Site

A responsive, multi-page car rental platform recreated from a Figma design using semantic HTML5 and pure CSS, without JavaScript or CSS frameworks.

---

## 📌 Problem Statement

Traditional car rental agencies often rely on phone calls, spreadsheets, or disconnected booking tools. These methods can make it difficult for customers to compare vehicles, check daily rental rates, and manage bookings efficiently.

Morent provides a clean, unified interface that combines a customer-facing rental platform with an admin dashboard. Customers can browse vehicles by category, explore vehicle specifications and reviews, complete a structured booking process, and view rental information. Administrators can monitor fleet activity and recent transactions through the dashboard.

---

## 🎯 Project Goals

- Recreate the Morent High Fidelity Figma design across five connected pages for mobile and desktop screens.
- Build the entire interface using semantic HTML5 and pure CSS, including Flexbox, CSS Grid, CSS custom properties, and media queries.
- Maintain a consistent header, footer, and reusable `.car-card` component across all pages.
- Provide accessible and clearly labelled form controls for search, category filtering, and rental checkout.
- Ensure the layout works across different screen sizes, starting from 320px, without horizontal page scrolling.

---

## 🛠 Tech Stack

**Frontend:**

- HTML5 — Semantic multi-page architecture.
- CSS3 — Pure CSS, custom properties, Flexbox, CSS Grid, and media queries.

**Typography and Design:**

- Google Fonts — Plus Jakarta Sans.
- Figma — High Fidelity design reference.

**Build and Development Tools:**

- Vite — Multi-page development server and static asset bundling.
- Git and GitHub — Version control and project hosting.
- GitHub Pages — Static site deployment.

---

## 🖥 Features

### 1. Home (`index.html`)

- Two promotional hero banners.
- Pick-Up and Drop-Off scheduling section.
- Horizontally scrollable Popular Cars section on mobile.
- Recommended Cars grid.
- Shared header and footer.

### 2. Category (`category.html`)

- CSS-only collapsible filter panel on mobile.
- Desktop filter sidebar.
- Vehicle type, seating capacity, and price range filters.
- Responsive vehicle catalog displaying nine cars.

### 3. Car Details (`detail.html`)

- Nissan GT-R featured vehicle showcase.
- Vehicle image gallery with thumbnails.
- Detailed vehicle specifications.
- Customer reviews section.
- Recent Cars and Recommended Cars sections.

### 4. Payment (`payment.html`)

- Four-step rental checkout layout:
  - Billing Information.
  - Rental Information.
  - Payment Method.
  - Confirmation.
- Payment options for Credit Card, PayPal, and Bitcoin.
- Rental Summary card.

### 5. Admin Dashboard (`dashboard.html`)

- Sidebar navigation.
- Rental Details card with route map and schedule breakdown.
- Top 5 Car Rentals donut chart with an HTML/CSS legend.
- Recent Transactions section.

### 6. CSS-Only Interactions

- Mobile navigation drawer using the `#nav-toggle` checkbox.
- Header notification dropdown using hover and focus states.
- Interactive favorite heart controls using checkbox inputs.
- No JavaScript required.

---

## 📷 Screenshots

The following screenshots showcase the different pages and responsive layouts of the Morent project.

![Morent Screenshot 1](assets/images/Screenshot%20From%202026-12-12%2004-07-16.png)

![Morent Screenshot 2](assets/images/Screenshot%20From%202026-12-12%2004-08-40.png)

![Morent Screenshot 3](assets/images/Screenshot%20From%202026-12-12%2004-09-17.png)

![Morent Screenshot 4](assets/images/Screenshot%20From%202026-12-12%2004-09-54.png)

![Morent Screenshot 5](assets/images/Screenshot%20From%202026-12-12%2004-10-20.png)

---

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/morent-car-rental.git
cd morent-car-rental
```

### 2. Open the Project

You can open `index.html` directly in your browser or use a local development server, such as the VS Code Live Server extension.

### 3. Run with Vite (Optional)

If the project includes a Vite configuration and the required npm scripts, install the dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

### 4. Build for Deployment

```bash
npm run build
```

---

## 🧠 Challenges Faced

- **CSS-Only Interactive Controls:** Implementing the mobile navigation menu, collapsible category filters, and favorite heart controls without JavaScript. This involved using hidden checkbox inputs and the `:checked ~` sibling selector.
- **Responsive Grid Consistency:** Recreating the Figma mobile layout, including horizontally scrollable Popular Cars and compact Recommended Cars sections, while transitioning to two-, three-, and four-column CSS Grid layouts on larger screens.
- **Preventing Horizontal Overflow:** Ensuring the layout remains responsive and avoids unwanted horizontal scrolling on screens as small as 320px.
- **Transparent Car Images:** Preparing car images with transparent backgrounds so that white and metallic vehicles blend naturally into blue hero banners and white car cards.

---

## 📚 What I Learned

- How to structure a multi-page site using semantic HTML5 elements such as `header`, `nav`, `main`, `section`, `article`, `aside`, and `footer`.
- How to create reusable design tokens using CSS custom properties in `:root`.
- How to organize a shared CSS file for multiple pages.
- How to build responsive, mobile-first layouts using Flexbox, CSS Grid, and media queries.
- How to create reusable components such as `.car-card`, `.booking-card`, `.site-header`, and `.site-footer`.
- How to use Git and GitHub for version control and collaborative development.

---

## 🚀 Future Improvements

- Add interactive filtering by vehicle type, seating capacity, and maximum daily rental price.
- Implement dynamic image gallery switching on the car details page.
- Add automatic rental price calculations based on the selected rental period.
- Connect the booking forms and admin dashboard to a backend API and database.
- Introduce light and dark themes using CSS custom properties and `prefers-color-scheme`.
- Add user authentication and booking management features.

---

## 👨🏽‍💻 Author

Mecaly Luther

Email: [mecalyluther64@gmail.com](mailto:mecalyluther64@gmail.com)

Junior Developer | Software Engineering

Currently improving my frontend development skills through Rebase Code Camp.

**Personal Motto:** Disability is not inability.

Based in Cameroon 🇨🇲
