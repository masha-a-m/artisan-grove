# 🧺 Artisan Grove – Handcrafted Goods Store

A modern, responsive e-commerce landing page for an artisan goods store, built with **Tailwind CSS** and vanilla **JavaScript**. Inspired by Shopify’s clean aesthetic, it features a dynamic product grid, a persistent shopping cart (localStorage), and a smooth cart sidebar.

## ✨ Features

- **Fully responsive** – works on mobile, tablet, and desktop
- **Interactive product grid** – 6 handcrafted products with images, prices, and badges
- **Shopping cart drawer** – slide-out cart (Shopify‑style) with quantity controls
- **Persistent cart** – cart data saved in `localStorage` (remains after page reload)
- **Real‑time updates** – cart total, item count badge, and item list update instantly
- **Clean UI** – Tailwind CSS + custom fonts (Playfair Display + Inter)
- **Accessible interactions** – close cart with backdrop click or `Escape` key

## 🛠️ Tech Stack

- **HTML5**
- **Tailwind CSS** (via CDN)
- **JavaScript** (ES6)
- **Font Awesome 6** (icons)
- **Google Fonts**

## 📦 Included Products (Sample Data)

| Product                 | Price  | Category   |
|-------------------------|--------|------------|
| Rustic Earth Mug        | $38.00 | Ceramic    |
| Walnut Serving Board    | $62.00 | Woodwork   |
| Linen Woven Throw       | $89.00 | Textiles   |
| Hammered Copper Mug     | $45.00 | Metalwork  |
| Speckled Stone Vase     | $54.00 | Ceramic    |
| Hand-carved Spoons      | $34.00 | Woodwork   |

## 🚀 How to Run

1. **Download** the `index.html` file.
2. **Double‑click** it – it will open in your default browser.
3. No build steps, no server required. Works entirely client‑side.

> 💡 *For the best experience, use a modern browser (Chrome, Firefox, Safari, Edge).*

## 🧠 How the Cart Works

- Click **“Add to cart”** on any product → cart drawer opens automatically.
- Adjust quantities using the **`+` / `–`** buttons inside the cart.
- Remove an item with the **trash icon**.
- Use **“Clear cart”** to empty everything.
- Cart data persists even after refreshing the page.

## 🎨 Customisation Ideas

- Replace product images and details in the `products` array (inside the `<script>` tag).
- Modify colors by editing Tailwind classes (e.g., `bg-amber-800` → `bg-emerald-700`).
- Add a real checkout flow or integrate a payment gateway.
- Extend with more product fields (SKU, ratings, etc.).

## 📁 File Structure

```
artisan-grove-store/
└── index.html      # single file – contains all HTML, CSS, and JS
```

## 📄 License

Free to use, modify, and distribute for personal or commercial projects.

---

*Built with ☕ and a love for handmade things.*