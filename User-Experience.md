# User Experience

> AI-generated documentation — auto-updated on every push to main.

## 🛒 Customer Journey
The customer starts by browsing the homepage to view featured bikes and categories. They select a category to explore the catalog of bikes with filters and sorting options. Upon choosing a specific product, they view detailed specifications and customer reviews. The customer adds the product to their cart and adjusts the quantity as needed. They proceed to checkout, entering delivery or pickup options along with their address and payment information. After confirming their order, they receive a confirmation of their purchase. Finally, they can track their order status through the order history page.

## 📄 Pages
| Page                       | URL                     | What It Does                                     |
|---------------------------|-------------------------|--------------------------------------------------|
| Home                      | /                       | Displays hero section, featured bikes, and categories. |
| Catalog                   | /bikes                  | Shows a list of bikes with filters and sorting options. |
| Product Detail            | /bikes/[slug]          | Provides detailed specifications, reviews, and images of a selected bike. |
| Shopping Cart             | /cart                   | Allows users to view and modify items in their shopping cart. |
| Checkout                  | /checkout               | Collects delivery/pickup options, address, and payment information. |
| Order Confirmation        | /checkout/confirmation   | Displays confirmation of the order after checkout. |
| Order History             | /orders                 | Lists past orders for the user to review. |
| Order Detail              | /orders/[num]          | Shows detailed information and status timeline of a specific order. |
| Wishlist                  | /wishlist               | Displays items that the user has saved for later. |
| Search Results            | /search                 | Shows results based on user search queries. |
| Customer Profile          | /account                | Allows users to manage their account information. |
| Admin Dashboard           | /admin                  | Provides an overview of KPIs and revenue charts for admin users. |
| Product Management        | /admin/products         | Enables CRUD operations for products in the store. |
| Inventory Management      | /admin/inventory        | Allows admins to manage stock levels of products. |
| Analytics Reports         | /admin/reports          | Displays analytics data for business insights. |

## 🎨 Design System
### Colors
- Dark: #0f0f1a
- Dark Lighter: #1a1a2e
- Accent: #f59e0b
- Accent Hover: #d97706
- Accent Light: #fbbf24
- Muted: #94a3b8

### Typography
- Font Family: Inter (sans-serif)
- Heading Sizes: H1 - 3xl, H2 - 2xl, H3 - xl
- Body Sizes: Base - lg, Small - md

### Components
- Badge: Displays status or count.
- Bike Image Placeholder: Placeholder for bike images.
- Button: Standard clickable button for actions.
- Card: Container for displaying product information.
- Countdown Banner: Displays time-sensitive promotions.
- Dialog: Modal for user interactions.
- Empty State: Message displayed when no content is available.
- Input: Standard input fields for forms.
- Loading Spinner: Indicates loading state.
- Pagination: Navigation for multi-page content.
- Price Display: Formats and displays product prices.
- Select: Dropdown for selecting options.
- Skeleton: Placeholder for loading content.
- Star Rating: Displays user ratings for products.
- Textarea: Multi-line input for user comments.

### Animations
- Hover effects: Buttons and links change color on hover.
- Transitions: Smooth fade-in for elements when they appear.
- Loading states: Spinning loader displayed during data fetching.

## 📱 Responsive Design
The app is designed to be fully responsive, adapting layouts for mobile, tablet, and desktop views. On mobile, elements stack vertically for easy navigation, while on tablet and desktop, elements are arranged in a grid for optimal use of screen space. The design maintains usability and accessibility across all devices.