# Paradise Nursery Shopping Application

**Paradise Nursery** is an online houseplant shop built with React and Redux. Customers browse a range of houseplants, add them to a shopping cart, adjust quantities, and see their item count and total cost update live.

**Live app:** https://balisaf-ux.github.io/e-plantShopping/

## Features

### Landing Page
- Background image
- Company name: Paradise Nursery
- A paragraph about the company
- A **Get Started** button that opens the product listing page

### Product Listing Page
- Houseplants grouped into categories: Air Purifying, Aromatic Fragrant, Insect Repellent, Medicinal, and Low Maintenance
- Each plant shows a thumbnail, name, description and price
- An **Add to Cart** button that is disabled once the plant is in the cart

### Header (Product Listing and Cart pages)
- Navigation to Home, Plants and Cart
- A cart icon showing the total number of items in the cart, updated live

### Shopping Cart Page
- Total number of plants and total cost of the cart
- Each plant's thumbnail, name, unit price and subtotal
- Increase (+) and decrease (−) buttons for each plant
- A **Delete** button for each plant
- A **Checkout** button (shows "Coming Soon")
- A **Continue Shopping** button that returns to the product listing page

## Technologies
- React 18
- Redux Toolkit and React Redux (cart state in `CartSlice.jsx`)
- Vite
- GitHub Pages for deployment

## Run Locally

```bash
npm install
npm run dev
```

## Deploy

```bash
npm run deploy
```

## Project Structure

| File | Purpose |
|------|---------|
| `src/App.jsx` | Landing page and page switching |
| `src/AboutUs.jsx` | About the company |
| `src/ProductList.jsx` | Product listing page and header |
| `src/CartItem.jsx` | Shopping cart page |
| `src/CartSlice.jsx` | Redux slice for the cart |
| `src/store.js` | Redux store |
