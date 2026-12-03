# 🌿 Greenden

Greenden is a fully responsive plant shop website built with **HTML, Tailwind CSS and vanilla JavaScript**. The whole site is designed **mobile-first**: base classes style the mobile view, and `md:` classes adapt the layout for laptop and desktop screens.

🔗 **Live Demo:** [Add your GitHub Pages link here]

---

## 📸 Pages

| Page | Description |
|---|---|
| **Home** (`index.html`) | Hero section, About Us cards, Best Sellers, Customer Reviews, Newsletter signup |
| **Products** (`product.html`) | Search bar and a grid of 12 plants (2 columns on mobile, 4 on desktop) |
| **Contact** (`contact.html`) | Contact form with Name, Email and Message fields |

---

## ✨ Features

- **Mobile-first responsive design** using Tailwind's `md:` breakpoint
- **Toggleable hamburger menu** on mobile, written in a few lines of vanilla JavaScript (`classList.toggle`)
- **Sticky navbar** shared across all three pages
- **Custom logo** made with an inline SVG leaf icon and the Pacifico Google Font
- **Product grid** that switches from 2 columns (mobile) to 4 columns (desktop)
- **Hover effects** on cards, images and icons (lift, shadow and background change)
- **Search bar UI** on the products page (layout only, no filtering logic yet)
- **Contact form** with a clean layout and label sizes that scale up on larger screens (front-end only, no backend yet)
- **Reusable footer** with brand name and tagline

---

## 🛠️ Built With

- **HTML5** for page structure
- **Tailwind CSS** (via CDN) for styling
- **JavaScript (ES6)** for the mobile menu toggle
- **Google Fonts** (Pacifico) for the logo text
- **Heroicons-style inline SVGs** for icons

---

## 📁 Project Structure

```
greenden/
├── index.html
├── product.html
├── contact.html
├── script.js
├── images/
│   ├── header-img.webp
│   ├── plant_1.jpg
│   ├── plant_2.jpg
│   └── ...
└── README.md
```

---

## 🚀 Run Locally

1. Clone the repository
   ```bash
   git clone https://github.com/Sriram-3026/greenden-tailwind.git
   ```
2. Open the folder
   ```bash
   cd greenden-tailwind
   ```
3. Open `index.html` in your browser (or use the **Live Server** extension in VS Code).

No installation or build step is needed because Tailwind is loaded through the CDN.

---

## 💡 How the Mobile Menu Works

```js
const btn = document.getElementById("menu-btn");
const menu = document.getElementById("menu");

btn.addEventListener("click", () => {
    menu.classList.toggle("hidden");
    menu.classList.toggle("flex");
});
```

The hamburger icon is visible only on mobile (`md:hidden`). Clicking it toggles the `hidden` and `flex` classes on the menu. On desktop (`md:flex`), the menu links always show in a row.

---

## 🔮 Future Improvements

- Make the search bar filter products in real time
- Connect the contact form and newsletter to a backend or a form service
- Add a shopping cart and product detail pages
- Add a dark mode toggle

---

## 👤 Author

**Sriram**

- GitHub: [Sriram-3026](https://github.com/Sriram-3026)
- LinkedIn: [sriram-s3030](https://linkedin.com/in/sriram-s3030)
- Portfolio: [sriram-3026.github.io/Portfolio](https://sriram-3026.github.io/Portfolio/)

---



