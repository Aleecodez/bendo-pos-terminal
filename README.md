 Bendo POS - Sales Terminal Frontend Task

This is my submission for the Bendo POS Africa Internship assessment. I built a simple, responsive retail sales page using Vue.js that matches Bendo's actual branding and colors.

  Live Demo
[ View the live interactive terminal here](https://bendo-pos-terminal.vercel.app/)

  How I Built It
- Frontend Framework: Vue.js (using the Options API) to handle the page state and cart logic.
- Styling: Custom vanilla CSS. I didn't use any external UI frameworks (like Bootstrap or Tailwind) because I wanted to keep the code light and show that I can build clean, responsive layouts from scratch using CSS Grid and Flexbox.
- Branding: Added the official Bendo logo and used the brand's primary green colors to make it look like a native Bendo tool.

 Key Features
1. Search Bar:Cashiers can search for items by name or category in real-time. I also styled it using a clean, custom `icon-search.svg` icon.
2. Live Inventory Management: When you click "Add to Order," the stock count drops immediately on the dashboard. If you increase, decrease, or delete an item in the cart, the stock updates automatically.
3. Cart & Checkout Simulation: Calculates the subtotal and total instantly, handles out-of-stock limits, and clears the cart when you click the "Pay" button.

Local Setup Instructions
```bash
# Clone the repository
git clone [https://github.com/Aleecodez/bendo-pos-terminal](https://github.com/Aleecodez/bendo-pos-terminal)

