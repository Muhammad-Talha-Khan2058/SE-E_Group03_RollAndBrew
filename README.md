# Roll & Brew — Board Game Café

Roll & Brew is our **SE-E Group 03** web project: a multi-page website for a neighborhood board game café in F-7 Markaz, Islamabad, built with plain HTML5, CSS3, vanilla JavaScript, and Bootstrap 5 (on select pages).

- **Site Title:** Roll & Brew — Board Game Café
- **Category:** Board Game Café / Local Business & Interactive Community Website
- **Theme:** Cozy tabletop and coffee lounge look built around dark espresso brown (`#351f12` / `#26150c`), warm cream (`#f6efe2` / `#efe4d1`), and caramel (`#c28144`), pairing `Fraunces` headings with `Plus Jakarta Sans` body text.

---

## Project Links

- **Live Website: https://muhammad-talha-khan2058.github.io/SE-E_Group03_RollAndBrew/
- **Google Form (User Feedback): https://docs.google.com/forms/d/e/1FAIpQLSe7cHEwfwO6mxno4MsARb1lTzET_0HwThfNX-YPHQLpze7Hfg/viewform?usp=publish-editor
- **GitHub Repository:** https://github.com/Muhammad-Talha-Khan2058/SE-E_Group03_RollAndBrew

---

## Features Overview

| Feature | Category | Page | Member |
| --- | --- | --- | --- |
| Hero banner, daily hours & Game of the Week spotlight | Data & Display | `index.html` | Fatima Noor |
| Café story, table capacity card, values & team roles | Data & Display | `pages/about.html` | Fatima Noor |
| Table reservation & inquiry form with inline validation | Forms & Input | `pages/contact.html` | Fatima Noor |
| Shared mobile hamburger navigation menu & escape/outside-click close | Responsive & Accessible | All pages (`js/script.js`, `css/theme.css`) | Fatima Noor, Uzair Imran |
| 16-title Board & Card Games catalog with live availability badges | Data & Display | `pages/board-games.html`, `pages/card-games.html` | Hareem Sheraz |
| Search, category, player-count, difficulty & status filtering | Interaction | `pages/board-games.html`, `pages/card-games.html` | Hareem Sheraz |
| Dynamic `?id=` game lookup with rules, setup & missing-ID fallback | Logic & Calculation | `pages/game-details.html` | Hareem Sheraz |
| Snacks & Drinks menus with search, dietary/drink filters & "+ Add" toasts | Interaction | `snacks.html`, `drinks.html` | Muhammad Talha Khan |
| Cross-page bill item storage & live navbar badge sync (`#navBillCount`) | State & Memory | `snacks.html`, `drinks.html`, `bill.html` (`app.js`, `js/script.js`) | Muhammad Talha Khan |
| Bill Estimator with item steppers, table fee (`Rs 300/hr`), `ROLL10` promo & per-player split | Logic & Calculation | `bill.html` | Muhammad Talha Khan |
| Order confirmation receipt modal & clear/reset controls | Forms & Input | `bill.html` | Muhammad Talha Khan |
| 8-event tabletop calendar with type filters, search, date sort & live countdown | Data & Display | `pages/events.html` | Huda Talal |
| "Interested" event bookmarking saved across reloads | State & Memory | `pages/events.html` | Huda Talal |
| Event Sign-up form with `?event=` pre-fill, live validation & waitlist fallback | Forms & Input | `pages/signup.html` | Huda Talal |
| Live event fee calculator with player stepper & `ROLL10` 10% discount | Logic & Calculation | `pages/signup.html` | Huda Talal |
| 12-photo Gallery with saved category filter, SVG fallbacks & keyboard lightbox | Responsive & Accessible | `pages/gallery.html` | Huda Talal |
| 7-question weighted Board Game Matcher Quiz with skip handling & tie-breakers | Logic & Calculation | `pages/quiz.html` | Uzair Imran |
| Saved last quiz match banner & result restoration (`localStorage`) | State & Memory | `pages/quiz.html` | Uzair Imran |
| Weekend Dice Discount roller (Sat/Sun active, weekday countdown, 1 roll/day, confetti on 6) | Interaction | `pages/dice.html` | Uzair Imran |
| PKR café order calculator with automatic weekend discount (capped at 40%) | Logic & Calculation | `pages/dice.html` | Uzair Imran |
| Reduced-motion support, skip links, keyboard radio/dice controls & ARIA live regions | Responsive & Accessible | `pages/quiz.html`, `pages/dice.html`, `pages/membership.html` | Uzair Imran |
| Club Membership tiers with Monthly/Yearly toggle, savings calculator & digital member card | State & Memory | `pages/membership.html` | Uzair Imran |
| Membership sign-up/upgrade modal with Pakistani phone & date validation | Forms & Input | `pages/membership.html` | Uzair Imran |
| FAQ `<details>`/`<summary>` accordion & 4 House Rules | Data & Display | `pages/faq.html` | Hooriya Zehra |
| Islamabad address, landmarks, parking, hours table & map card with directions link | Data & Display | `pages/location.html` | Hooriya Zehra |
| Visitor feedback form with topic selector, 1–5 rating & thank-you message | Forms & Input | `pages/feedback.html` | Hooriya Zehra |

---

## Team Contributions

| Name | Roll No | Pages Built | Features Built |
| --- | --- | --- | --- |
| Uzair Imran | `26i-3157` | `pages/quiz.html`, `pages/dice.html`, `pages/membership.html` | Weighted 7-question Game Quiz with `localStorage` persistence; Weekend Dice roller with weekday countdown, confetti, and PKR order calculator; Membership plans, Monthly/Yearly toggle, savings calculator, validated sign-up modal, digital pass card, and FAQ; unified cross-page theme/navigation stylesheet (`css/theme.css`). |
| Hareem Sheraz | `26i-3235` | `pages/board-games.html`, `pages/card-games.html`, `pages/game-details.html` | 16-game catalog (`js/games-data.js`), live search and multi-filter controls (`js/games.js`), availability status badges, and dynamic `?id=` game rules/details view with invalid-ID fallback. |
| Huda Talal | `26i-3239` | `pages/events.html`, `pages/signup.html`, `pages/gallery.html` | Shared events dataset (`js/data.js`), Events filter/sort/countdown and `localStorage` "Interested" bookmarks, Event Sign-up form with validation, waitlist handling, and `ROLL10` fee calculator, plus 12-photo Gallery with saved category filter and keyboard-accessible lightbox. |
| Muhammad Talha Khan | `26i-3241` | `snacks.html`, `drinks.html`, `bill.html` | Searchable Snacks and Drinks menus, shared `localStorage` bill sync and live `#navBillCount` navbar badge (`app.js`), and interactive Bill Estimator with table fee toggle, `ROLL10` promo code, split-bill calculator, and receipt modal. |
| Fatima Noor | `26i-3250` | `index.html`, `pages/about.html`, `pages/contact.html` | Home page hero, Game of the Week spotlight, and quick section links; About Us story, capacity highlight, and team cards; Contact / Table Reservation form with validation; mobile menu script (`js/script.js`); `images/logo.png` and `images/background.jpg`. |
| Hooriya Zehra | `26i-3265` | `pages/faq.html`, `pages/location.html`, `pages/feedback.html` | FAQ accordion and 4 House Rules; Location & Hours page with F-7 Markaz details, hours table, and map card; Feedback form with 1–5 rating and confirmation handler in `js/script.js`. |

---

## Project Structure

```text
SE-E_Group03_RollAndBrew/
├── index.html          # Home page
├── snacks.html         # Snacks menu
├── drinks.html         # Drinks menu
├── bill.html           # Bill estimator & split-bill calculator
├── app.js              # Shared snacks/drinks/bill cart helpers
├── style.css           # Stylesheet for snacks, drinks & bill pages
├── pages/              # Subpages (games, events, signup, gallery, quiz, dice, membership, about, faq, location, feedback, contact)
├── css/                # Page stylesheets + unified css/theme.css
├── js/                 # Page scripts + shared js/script.js
├── images/             # Logo & hero background image
└── docs/               # AI session logs, prototype scans & feedback photos
```

---

## Running Locally

1. Clone or download the repository:
   ```bash
   git clone https://github.com/Muhammad-Talha-Khan2058/SE-E_Group03_RollAndBrew.git
   ```
2. Open `index.html` directly in a browser, or run a local static server (such as VS Code Live Server) from the repository root so all relative paths work across root pages and `pages/`.

---

## AI Image Disclosure

AI-generated images used on this site (including the logo and hero background) were generated with [TODO: AI tool name] (see individual AI session logs in `docs/ai-logs/` for session notes).

---

## User Feedback Form

- **Project Feedback Survey:** [Submit Feedback via Google Form](https://forms.gle/urnuiyq2JrED1Ltc9)
