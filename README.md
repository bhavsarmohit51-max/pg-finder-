# PG Finder — Student Accommodation Explorer (Frontend Demo)

> **Important Disclaimer:** PG Finder is a **frontend demo project built for a BCA final-year & Frontend Development Internship portfolio**. It is **not a production-ready booking platform**. All 15 property listings, owner names, phone numbers, reviews, and addresses are **fictional sample data** stored locally in JSON.

A modern, responsive React web application that helps college students explore PG accommodations, hostels, and mess facilities near colleges across Maharashtra (**Nashik, Pune, Mumbai, Jalgaon, and Chhatrapati Sambhajinagar**).

---

## Project Overview

Moving to a new city for college often means juggling scattered WhatsApp messages and confusing rent details. **PG Finder** demonstrates how a clean, accessible, mobile-first frontend interface can organize student housing discovery using reusable React components, client-side filtering/sorting, routing, and `localStorage` persistence — with **zero backend, database, or paid APIs**.

---

## Features

- **Home Page (`/`)**
  - Responsive navbar with brand logo, active link highlighting, saved favourites count badge, and dark/light mode toggle
  - Hero section with college keyword & city search bar redirecting to filtered results
  - Quick category cards: **Boys PG**, **Girls PG**, **Co-living**, and **Mess**
  - Featured sample PG listings grid
  - Why Choose PG Finder section, fictional student testimonials, CTA banner, and footer

- **Explore Listings Page (`/listings`)**
  - Combined multi-criteria filtering:
    - College / keyword search
    - City filter (Nashik, Pune, Mumbai, Jalgaon, Chhatrapati Sambhajinagar)
    - Minimum and maximum monthly rent
    - Maximum distance from college
    - Gender category (`Boys`, `Girls`, `Unisex`)
    - Food availability (`Included`, `Not Included`)
    - Accommodation type (`PG`, `Hostel`, `Mess`)
  - Client-side sorting: Recommended, Price Low → High, Price High → Low, Distance Nearest First
  - Desktop sticky filter sidebar & accessible mobile slide-over filter drawer (with `Escape` key support)
  - Results count, Reset Filters button, Loading spinner, Empty state, Error state, and Load More pagination

- **Listing Details Page (`/listings/:id`)**
  - Interactive photo gallery with thumbnail selection
  - Rent, security deposit, room type, occupancy, food details, address, rules, and amenities with Lucide icons
  - Map placeholder (no paid Maps API)
  - Fictional student reviews and fictional caretaker contact card
  - Frontend-only enquiry form with validation, inline error feedback, and simulated success message
  - Save/remove favourite button and similar PG recommendations
  - Graceful `NotFound` view for invalid listing IDs

- **Favourites Page (`/favourites`)**
  - Displays all bookmarked PGs persisted in `localStorage`
  - Individual remove button and Clear All button
  - Clean empty state guiding users back to `/listings`

- **Dark Mode & Accessibility**
  - Class-based dark mode persisted via `localStorage` (with system preference fallback)
  - Semantic HTML, accessible labels, keyboard navigation, and visible focus rings
  - Mobile-first responsive layout (mobile, tablet, laptop, desktop)

---

## Tech Stack

| Layer | Technology |
| --- | --- |
| UI Library | React.js 18 |
| Build Tool | Vite 6 |
| Styling | Tailwind CSS v4 (`@tailwindcss/vite`) |
| Routing | React Router DOM v6 |
| Icons | Lucide React |
| Language | JavaScript (ES6+) — no TypeScript |
| Data & Persistence | Local JSON (`src/data/listings.json`) + `localStorage` |

---

## Screenshots

Add screenshots of your running local app inside a `docs/screenshots/` folder before publishing to GitHub, then keep these links updated:

| Home Page (Light Mode) | Explore Listings & Filters |
| --- | --- |
| `docs/screenshots/home-light.png` | `docs/screenshots/listings-page.png` |

| Listing Details & Demo Form | Favourites & Dark Mode |
| --- | --- |
| `docs/screenshots/details-page.png` | `docs/screenshots/favourites-dark.png` |

*(Preview asset placeholders included inside `public/images/` for all sample listings so the app works reliably offline.)*

---

## Installation Instructions

### Prerequisites
- [Node.js LTS](https://nodejs.org/) (v18 or higher) and `npm`

### Steps to Run Locally

```bash
# 1. Clone the repository
git clone https://github.com/bhavsarmohit51-max/pg-finder-.git

# 2. Navigate into the project directory
cd pg-finder-

# 3. Install dependencies
npm install

# 4. Start the Vite development server
npm run dev
```

Open the local URL printed in your terminal (usually `http://localhost:5173`).

### Production Build & Preview

```bash
# Create an optimized static build in dist/
npm run build

# Preview the built app locally
npm run preview
```

---

## Folder Structure

```text
pg-finder/
├── public/
│   └── images/                  # Local interior/facility sample images
├── src/
│   ├── components/
│   │   ├── common/
│   │   │   ├── EmptyState.jsx
│   │   │   ├── ErrorState.jsx
│   │   │   ├── LoadingSpinner.jsx
│   │   │   └── ThemeToggle.jsx
│   │   ├── filters/
│   │   │   ├── FilterDrawer.jsx
│   │   │   ├── FilterSidebar.jsx
│   │   │   ├── FoodFilter.jsx
│   │   │   ├── GenderFilter.jsx
│   │   │   ├── PriceRangeFilter.jsx
│   │   │   ├── SearchBar.jsx
│   │   │   └── SortDropdown.jsx
│   │   ├── layout/
│   │   │   ├── Footer.jsx
│   │   │   ├── Navbar.jsx
│   │   │   └── PageHeader.jsx
│   │   └── listings/
│   │       ├── AmenityBadge.jsx
│   │       ├── ContactForm.jsx
│   │       ├── FavouriteButton.jsx
│   │       ├── ListingCard.jsx
│   │       └── ListingGrid.jsx
│   ├── context/
│   │   ├── FavouriteContext.jsx
│   │   └── ThemeContext.jsx
│   ├── data/
│   │   └── listings.json        # 15 fictional Maharashtra sample listings
│   ├── hooks/
│   │   └── useFavourites.js
│   ├── pages/
│   │   ├── Favourites.jsx
│   │   ├── Home.jsx
│   │   ├── ListingDetails.jsx
│   │   ├── Listings.jsx
│   │   └── NotFound.jsx
│   ├── utils/
│   │   ├── filterListings.js
│   │   └── sortListings.js
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
├── .gitignore
├── index.html
├── package.json
├── README.md
└── vite.config.js
```

---

## React Concepts Used

- **Functional Components & Props:** Every UI unit is a small, reusable component configured through props.
- **State Management (`useState`):** Controls search inputs, filter selections, sorting, mobile drawers, gallery selection, pagination, and form data.
- **Side Effects (`useEffect`):** Synchronizes dark mode and favourites to `localStorage`, listens for `Escape` key in the mobile filter drawer, handles simulated loading timers, and syncs URL query params.
- **Context API (`createContext`, `useContext`):** Shares theme state (`ThemeContext`) and saved listings (`FavouriteContext`) across pages without prop drilling.
- **Custom Hook (`useFavourites`):** Encapsulates context lookup and provides a friendly error if used outside its provider.
- **React Router DOM v6:** Client-side navigation via `BrowserRouter`, `Routes`, `Route`, `Link`, `NavLink`, `useNavigate`, `useParams`, and `useSearchParams`.
- **Controlled Forms & Validation:** Manages enquiry form inputs via state with clean regex/length validation.
- **Immutable Array Operations:** Uses `.filter()`, `.map()`, and `[...listings].sort()` so React state and JSON source data are never mutated directly.

---

## Future Improvements

If extended beyond a frontend demo into a full-stack application, useful next steps would include:

- Connecting to a REST API / Node.js + Express + MongoDB backend for live listings and real enquiries
- User authentication for students and property owners
- Interactive map integration using Leaflet / OpenStreetMap with campus markers
- Roommate matching and side-by-side PG comparison table
- Automated unit and component tests using Vitest + React Testing Library

---

## License

Created for educational and portfolio demonstration purposes. All listing content is fictional sample data.
