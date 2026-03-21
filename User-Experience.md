# User Experience

> AI-generated documentation — auto-updated on every push to main.

## 🛒 Customer Journey
1. Users browse the homepage to view featured bikes and categories. 
2. Users select a category to filter the bike catalog. 
3. Users click on a product to view detailed specifications and reviews. 
4. Users add the selected product to their shopping cart. 
5. Users proceed to checkout to enter delivery or pickup information and payment details. 
6. Users receive an order confirmation after completing the checkout process. 
7. Users can track their order status through the order history page.

## 📄 Pages
| Page                       | URL                      | What It Does                                      |
|---------------------------|--------------------------|---------------------------------------------------|
| Home                      | /                        | Displays hero section, featured bikes, and categories. |
| Catalog                   | /bikes                   | Shows a list of bikes with filtering and sorting options. |
| Product Detail            | /bikes/[slug]           | Provides detailed information, specifications, and reviews for a specific bike. |
| Shopping Cart             | /cart                    | Allows users to view and modify items in their shopping cart. |
| Checkout                  | /checkout                | Collects delivery/pickup information and payment details. |
| Order Confirmation        | /checkout/confirmation    | Displays order confirmation details after purchase. |
| Order History             | /orders                  | Lists past orders for user reference.             |
| Order Detail              | /orders/[num]           | Shows detailed status timeline for a specific order. |
| Wishlist                  | /wishlist                | Displays saved items for future consideration.    |
| Search Results            | /search                  | Shows product search results based on user queries. |
| Customer Profile          | /account                 | Allows users to manage their profile and account settings. |
| Admin Dashboard           | /admin                   | Provides an overview of KPIs and revenue charts.  |
| Product Management        | /admin/products          | Enables CRUD operations for product management.   |
| Inventory Management      | /admin/inventory         | Allows stock management for products.             |
| Analytics Reports         | /admin/reports           | Displays analytics and performance reports.       |

## 🎨 Design System
### Colors
- Primary Dark: #0f0f1a
- Accent: #f59e0b
- Accent Hover: #d97706
- Accent Light: #fbbf24
- Muted: #94a3b8

### Typography
- Font Family: Inter (sans-serif)
- Heading Sizes: 3xl for main headings, lg for subheadings
- Body Sizes: Standard body text size

### Components
- Badge: Displays status or category labels.
- Bike Image Placeholder: Placeholder for bike images.
- Button: Standard clickable action element.
- Card: Container for displaying product information.
- Countdown Banner: Displays time-limited offers.
- Dialog: Modal for user interactions.
- Empty State: Displays when no items are available.
- Input: Standard text input field.
- Loading Spinner: Indicates loading state.
- Pagination: Navigates through pages of results.
- Price Display: Shows product pricing.
- Select: Dropdown for selecting options.
- Skeleton: Placeholder for loading content.
- Star Rating: Displays product ratings.
- Textarea: Multi-line input field for user comments.

### Animations
- Hover effects on buttons and links change color to accent hover.
- Smooth transitions for page loads and component visibility.
- Loading states feature a spinner animation for user feedback.

## 📱 Responsive Design
- Mobile: Single-column layout with touch-friendly elements.
- Tablet: Two-column layout for product listings and larger touch targets.
- Desktop: Multi-column layout with additional features and detailed views.