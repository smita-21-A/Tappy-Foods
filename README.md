# 👑 GourmetGlide — Luxury Food Curation Platform

Welcome to **GourmetGlide**, a highly premium, startup-grade food curation and delivery landing page. Unlike corporate utility designs like Swiggy, Zomato, or Uber Eats, GourmetGlide is inspired by high-end Michelin-starred dining directories, featuring a sleek, dark obsidian theme with glowing champagne-gold accents.

✨ **Built in 2026 with 100% Pure HTML5 & CSS3. Absolutely zero JavaScript!** ✨

---

## 📁 Project Structure

The project is structured neatly into separate folders to keep styles and assets organized:

```text
📁 gourmet-glide-static/
│
├── 📄 index.html         # 🏗️ Core HTML5 structure & sections
│
├── 📁 css/               # 🎨 Stylesheet directory
│   └── 📄 style.css      # 💅 Luxury design system & CSS-only interactions
│
└── 📄 README.md          # 📖 Documentation (this file!)
```

---

## 🚀 How to Run the Project

This project is built to run directly on standard browser environments without compiling or bundlers:

1. **Open the Project Folder** in VS Code: `File -> Open Folder -> gourmet-glide-static`.
2. **Install Live Server**: If you haven't already, install the **Live Server** extension in VS Code.
3. **Launch the Server**: Right-click `index.html` and select 💻 **Open with Live Server**.
4. **Behold!** The website will launch automatically in your browser (typically at `http://127.0.0.1:5500/index.html`).

---

## 🎨 Design Aesthetics & Color Palette

GourmetGlide utilizes a premium, cinematic design system:

*   **Obsidian Black** (`#070A13`): The main background, setting a high-end, exclusive atmosphere.
*   **Champagne Gold** (`#D4AF37`): Key accent colors representing luxury.
*   **Burnt Copper** (`#FF7B54`): Interactive states and buttons.
*   **Translucent Charcoal** (`rgba(15, 20, 35, 0.65)`): Glassmorphism panels with 20px blurs and thin borders.
*   **Typography**: Headings use **Syne** (for bold, geometric, editorial styling) and body text uses **Plus Jakarta Sans** (clean and elegant).

---

## ⚡ Zero-JS Interactive Architecture (CSS Hacks)

Since the platform uses **strictly zero JavaScript**, all advanced user actions are accomplished using creative CSS3 techniques:

*   🛒 **Slide-out Cart Drawer**: Uses hidden checkboxes (`#cart-toggle-checkbox`) linked to nav button labels. Checking it translates the cart sidebar from `translateX(100%)` to `translateX(0)`.
*   🔍 **Search Overlay Dropdown**: Clicking the search icon toggles `#search-toggle-checkbox`, sliding down the search drawer.
*   🍔 **Mobile Hamburger Menu**: Activating `#menu-toggle-checkbox` slides in the navigation menu on tablet/mobile screens.
*   ❤️ **Favorites Toggle**: Heart icons on restaurant cards are linked to individual checkboxes. Checking them paints the heart filled red (`font-weight: 900; color: #FF3E6C`).
*   📥 **Add to Cart Quantity Sync**: Clicking "Add to Cart" triggers a checkbox which immediately swaps the button layout for custom quantity counters (`- 1 +`).
*   💬 **Testimonials Carousel**: Pagination dots are linked to radio button inputs (`#t-slide-1`, etc.) which transition-translate the slide container strip horizontally.
*   ❓ **FAQ Accordion**: Built using semantic HTML5 `<details>` and `<summary>` tags with styled expand/collapse heights.
*   ⏱️ **Screen Preloader**: Dissolves automatically after a 2.2-second delay using `@keyframes preloaderFade` which reduces opacity to `0` and sets `pointer-events: none`.

---

## 📱 Responsiveness Breakpoints

The layouts adjust dynamically across various devices:

| Device | Breakpoint | Layout Adjustment |
| :--- | :--- | :--- |
| 🖥️ **Desktop** | `1440px` and above | Full wide grid layouts with all floating elements visible. |
| 💻 **Laptop** | `1024px` | Hero section switches to a single column; stats grid adapts. |
| 📟 **Tablet** | `768px` | Navigation links collapse into the hamburger slide drawer; sidebars take full width. |
| 📱 **Mobile** | `320px` to `480px` | Layout condenses into single-column grids; floating orb badges hide to maintain clean content alignment. |

---

*Enjoy curating your dining experiences on GourmetGlide!* 🥂
