# 🛒 Shopping Cart Project

A lightweight, responsive front-end e-commerce shopping cart web application built using vanilla HTML, CSS, and JavaScript. This project demonstrates core client-side e-commerce functionality, including product display, cart management, and dynamic total calculation.

## ✨ Features

* **Product Showcase:** Displays a catalog of 8 distinct products with dedicated imagery.
* **Interactive Cart:** Add items to the cart, adjust product quantities, or remove items dynamically.
* **Real-Time Calculations:** Automatically updates item counts, subtotals, and total prices as the cart changes.
* **Responsive Design:** Styled with custom CSS to adapt smoothly across desktop, tablet, and mobile viewports.
* **Zero Dependencies:** Built purely with standard web technologies—no frameworks or build tools required.

## 📁 Project Structure

```text
shopping-cart-project/
├── images/               # Product image assets
│   ├── product1.jpg
│   ├── product2.jpg
│   ├── product3.jpg
│   ├── product4.jpg
│   ├── product5.jpg
│   ├── product6.jpg
│   ├── product7.jpg
│   └── product8.jpg
├── index.html            # Main HTML structure and layout
├── style.css             # Custom styling and responsive rules
├── script.js             # Shopping cart logic and DOM manipulation
└── README.md             # Project documentation
```

## 🛠️ Technologies Used

* **HTML5:** Semantic markup for the storefront and cart interface.
* **CSS3:** Custom styling, layout grid/flexbox, and visual transitions.
* **JavaScript (ES6+):** Event handling, state management, and dynamic UI updates.

## 🚀 Getting Started

Because this is a static front-end project, no server setup or package installation is needed.

1. **Extract the Archive:**
   Unzip `shopping-cart-project.zip` to your desired folder.
2. **Navigate to the Directory:**
   Open the `shopping-cart-project/` folder.
3. **Launch the App:**
   Double-click `index.html` to open it directly in your default web browser.

*(Optional)* For the best development experience, you can serve the folder using a local development server such as the **Live Server** extension in VS Code or Python's built-in HTTP server:
```bash
python -m http.server 8000
```
Then visit `http://localhost:8000` in your browser.

## 💡 Future Enhancements

* Persist cart items across browser reloads using `localStorage`.
* Add product filtering, search, and category sorting.
* Implement a simulated checkout modal and order confirmation flow.

## 📄 License

This project is open-source and available for personal and educational use.