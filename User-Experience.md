# User Experience

> AI-generated documentation — auto-updated on every push to main.

## 🛒 Customer Journey
1. The user browses the homepage to view featured bikes and categories.
2. The user selects a category to explore various bike options.
3. The user clicks on a product to view detailed specifications and reviews.
4. The user adds the desired product to the shopping cart.
5. The user proceeds to checkout to enter delivery or pickup information and payment details.
6. The user receives an order confirmation after successful payment.
7. The user can track their order status through the order history page.

## 📄 Pages
| Page                       | URL                     | What It Does                                         |
|---------------------------|-------------------------|-----------------------------------------------------|
| Home                      | /                       | Displays hero section, featured bikes, and categories. |
| Catalog                   | /bikes                  | Shows a list of bikes with filters and sorting options. |
| Product Detail            | /bikes/[slug]           | Displays product specifications, reviews, and images. |
| Shopping Cart             | /cart                   | Allows users to view and modify cart items and quantities. |
| Checkout                  | /checkout               | Collects delivery/pickup information and payment details. |
| Order Confirmation        | /checkout/confirmation   | Confirms the order and displays order summary.     |
| Order History             | /orders                 | Lists past orders with status updates.              |
| Order Detail              | /orders/[num]           | Shows detailed information and status timeline for a specific order. |
| Wishlist                  | /wishlist               | Displays saved items for future purchase.           |
| Search Results            | /search                 | Shows product search results based on user queries. |
| Customer Profile          | /account                | Allows users to manage their profile and settings.  |
| Admin Dashboard           | /admin                  | Displays KPIs and revenue charts for site management. |
| Product Management        | /admin/products         | Enables CRUD operations for product management.     |
| Inventory Management      | /admin/inventory        | Manages stock levels for products.                   |
| Analytics Reports         | /admin/reports          | Provides analytics and insights on sales and performance. |

## 🎨 Design System
### Colors
- Dark: #0f0f1a
- Dark Lighter: #1a1a2e
- Accent: #f59e0b
- Accent Hover: #d97706
- Accent Light: #fbbf24
- Muted: #94a3b8

### Typography
- Font Family: Inter, system-ui, sans-serif
- Heading Sizes: H1 - 3xl, H2 - 2xl, H3 - xl
- Body Sizes: Base - lg, Small - md

### Components
- Badge: Displays status or category labels.
- Bike Image Placeholder: Placeholder for bike images.
- Button: Standard button for actions.
- Card: Container for displaying product information.
- Countdown Banner: Displays time-limited offers.
- Dialog: Modal for confirmations or alerts.
- Empty State: Message for empty lists or sections.
- Input: Standard input field for forms.
- Loading Spinner: Indicates loading state.
- Pagination: Controls for navigating through pages of results.
- Price Display: Formats and displays product prices.
- Select: Dropdown for selecting options.
- Skeleton: Placeholder for loading content.
- Star Rating: Displays product ratings.
- Textarea: Multi-line input for user comments.

### Animations
- Hover Effects: Buttons and links change color on hover.
- Transitions: Smooth fade-in for elements on load.
- Loading States: Spinners and skeletons indicate loading processes.

## 📱 Responsive Design
- Mobile: Single-column layout with touch-friendly elements.
- Tablet: Two-column layout for product listings and enhanced navigation.
- Desktop: Multi-column layout with sidebars for filtering and sorting options.