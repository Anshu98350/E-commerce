A single-page, front-end-only e-commerce UI built with HTML + CSS + vanilla JavaScript. It simulates product browsing, searching, filtering, sorting, and a fully functional cart with live totals.

Key features
Responsive layout with sticky navbar and a mobile hamburger menu.
Product catalog (6 demo products) with:
Live search (by name/description/category)
Category filter
Sort (Featured / Price low-high / Price high-low / Name A-Z)
Cart (client-side only):
Add items from product cards
Change quantities (+ / -)
Remove items
Live subtotal, savings, and grand total
Savings rule (demo): 8% off subtotal when cart has 2+ items
Checkout button (demo):
Shows a toast message
Clears the cart after checkout
Prevents checkout when cart is empty
Toast notifications for “Added to cart” and checkout messages.
Scroll reveal animations via IntersectionObserver (with reduced-motion fallback).
Contact form (demo):
Validates required fields (native HTML)
On submit, shows a demo success message and resets the form.
File structure
index.html: Everything is contained here:
Full styling in a <style> block
App logic and DOM rendering in a <script> block
Product data stored in a products array
Cart state stored in a Map (state.cart) keyed by product id
How it works (implementation notes)
State:
state.query, state.sort, state.category
state.cart as Map<productId, { product, qty }>
Rendering:
renderProducts() builds product cards based on filters/sort.
renderCartItems() builds cart rows based on current state.cart.
updateCartUI() recomputes totals and re-renders the cart section.
How to run
Since it is front-end only:

Open index.html in a browser.
Alternatively, you can serve it via any static server.
Live demo / Repo
GitHub: https://github.com/Anshu98350/E-commerce
