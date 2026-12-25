# Horologe

A web development project for an online watch store. This project demonstrates a complete e-commerce experience including product browsing, search functionality, and shopping cart management.

## Project Structure

```
/
├── index.html      - Main product catalog page
├── cart.html       - Shopping cart page
├── about.html      - About us page
├── css/
│   ├── theme.css   - Primary styling
│   ├── theme2.css  - Alternative styling
│   └── style_images.css - Image-related styles
├── js/
│   ├── product.js  - Add to cart functionality
│   ├── search.js   - Product search/filter
│   └── cart.js     - Cart management, order processing
├── assets/
│   └── images/     - Product images and icons
```

## Features

- **Product Catalog**: Display of featured watches with prices and quantities
- **Search Functionality**: Filter products by name in real-time
- **Shopping Cart**: 
  - Add/remove items
  - Update quantities
  - Calculate total bill
  - Order completion with validation
- **Responsive Design**: Works on mobile and desktop
- **Local Storage**: Cart persistence using browser localStorage

## How to Run

1. Open `index.html` in any modern web browser
2. Browse the featured watches
3. Use the search bar to filter products by name
4. Click "Add to cart" on any product
5. View your cart via the cart icon or visit `cart.html`
6. Complete checkout by providing shipping information

## Technologies Used

- HTML5
- CSS3 (Flexbox layout, responsive design)
- Vanilla JavaScript
- localStorage API for cart persistence

## Project Notes

This is a group web development project created for educational purposes. The website is designed for demonstration and learning purposes, focusing on front-end web development skills including DOM manipulation, event handling, and responsive design.

Images used in the product catalog are stored in `assets/images/` and include various watch models for demonstration.