# Netflix Pakistan – Landing Page Clone

A pixel-inspired recreation of the Netflix sign-up/landing page, built with plain HTML and CSS. The project replicates the hero banner, trending carousel, membership benefits, FAQ accordion, and footer sections found on Netflix's regional landing pages — localized for the Pakistan market (PKR pricing).

---

## 📸 Preview

<img width="1842" height="875" alt="image" src="https://github.com/user-attachments/assets/1044446b-1f53-465d-89a7-d85e856a7a20" />

<img width="1861" height="862" alt="image" src="https://github.com/user-attachments/assets/191d7459-439b-4190-8b6f-66867d875208" />

<img width="1813" height="887" alt="image" src="https://github.com/user-attachments/assets/4caf519d-227b-46fe-8f34-287361ff7230" />

<img width="489" height="702" alt="image" src="https://github.com/user-attachments/assets/ba66147d-45bd-401e-90b5-7dcfc3b9d799" />

---

## ✨ Features

- **Hero Section** — Full-bleed background image, navigation bar with logo and Sign In button, and an email capture form.
- **Trending Now Carousel** — Numbered showcase of currently trending titles.
- **More Reasons to Join** — Four feature cards (Enjoy on your TV, Download to watch offline, Watch everywhere, Kids profiles) with custom SVG illustrations.
- **Frequently Asked Questions** — Hover-to-reveal accordion-style FAQ cards.
- **Email Capture (Get Started)** — Two call-to-action email input sections (hero and bottom of page).
- **Footer** — Multi-column footer with legal, account, and support links, plus language selector and reCAPTCHA notice.
- **Fully Responsive** — Custom breakpoints for tablets/small laptops (`max-width: 1024px`) and mobile devices (`max-width: 600px`).

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| **HTML5** | Page structure and semantic markup |
| **CSS3** | Styling, gradients, flexbox layout, and responsive media queries |
| **Google Fonts** | Open Sans, Roboto, Roboto Slab |
| **Inline SVG** | Netflix logo and feature icons |

No frameworks, build tools, or external JS libraries are used — this is a single self-contained static page.

---

## 📁 Project Structure

```
netflix-pakistan/
├── card.html          # Main page (markup + embedded CSS)
├── favicon.ico          # Site favicon (add your own)
└── README.md            # Project documentation
```

---

## 🚀 Getting Started

### Prerequisites
Nothing but a modern web browser. No package manager or build step required.

### Run Locally

1. Clone or download this repository:
   ```bash
   git clone https://github.com/Umaima-Mughal/netflix-responsive-ui.git
   cd netflix-responsive-ui
   ```
2. Open `card.html` directly in your browser, **or** serve it locally for the best experience:
   ```bash
   # Using Python
   python3 -m http.server 5500

   # Using Node (http-server)
   npx http-server .
   ```
3. Visit `http://localhost:5500` in your browser.

---

## 📱 Responsive Breakpoints

| Breakpoint | Target Devices |
|---|---|
| `> 1024px` | Desktops |
| `≤ 1024px` | Tablets / small laptops |
| `≤ 600px` | Mobile phones |

---

## ⚠️ Notes & Disclaimers

- This is a **fan-made / educational clone** built for learning HTML & CSS layout techniques (flexbox, gradients, responsive design). It is **not affiliated with, endorsed by, or connected to Netflix, Inc.** in any way.
- All Netflix branding, logos, and trademarks belong to their respective owners and are used here strictly for non-commercial, educational demonstration purposes.
- Movie/show poster images are pulled from third-party URLs and should be replaced with your own licensed assets for any production or portfolio use.

---

## 🗺️ Possible Improvements

- [ ] Replace external hotlinked images with locally hosted, optimized assets
- [ ] Convert accordion FAQ from `:hover` to `:focus`/click-based toggle for accessibility
- [ ] Add proper `alt` text to all images
- [ ] Extract inline `<style>` into a separate `styles.css` file
- [ ] Add basic JavaScript for form validation on the email inputs
- [ ] Improve accessibility (ARIA roles, keyboard navigation)

---

## 📄 License

This project is intended for educational/portfolio purposes only. Add a license of your choice (e.g., MIT) if distributing publicly, and ensure it does not imply endorsement by or affiliation with Netflix, Inc.

---

## 🙋 Author

**Umaima Mughal**
- GitHub: https://github.com/Umaima-Mughal
- Email: umaimamughal965@gmail.com
