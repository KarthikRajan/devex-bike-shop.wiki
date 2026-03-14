# User Experience

> AI-generated documentation — auto-updated on every push to main.

## 🛒 Customer Journey
1. The customer browses the homepage to view featured bikes and categories.
2. The customer selects a category to explore available bikes.
3. The customer clicks on a specific product to view detailed specifications and reviews.
4. The customer adds the product to their shopping cart and adjusts the quantity if needed.
5. The customer proceeds to checkout, entering delivery or pickup details and payment information.
6. The customer receives an order confirmation with a summary of their purchase.
7. The customer can track their order status through the order history page.

## 📄 Pages
| Page                     | URL                     | What It Does                                      |
|-------------------------|-------------------------|---------------------------------------------------|
| Home                    | /                       | Displays hero section, featured bikes, and categories. |
| Catalog                 | /bikes                  | Lists all bikes with filtering and sorting options. |
| Product Detail          | /bikes/[slug]           | Shows detailed specs, reviews, and images of a selected bike. |
| Shopping Cart           | /cart                   | Allows customers to view and modify items in their cart. |
| Checkout                | /checkout               | Collects delivery/pickup details and payment information. |
| Order Confirmation      | /checkout/confirmation   | Displays order summary and confirmation message. |
| Order History           | /orders                 | Lists past orders with status updates.             |
| Order Detail            | /orders/[num]           | Shows detailed information and status timeline for a specific order. |
| Wishlist                | /wishlist               | Displays saved items for future purchase.         |
| Search Results          | /search                 | Shows product search results based on user queries. |
| Customer Profile        | /account                | Allows customers to manage their profile information. |
| Admin Dashboard         | /admin                  | Provides KPIs and revenue charts for store management. |
| Product Management      | /admin/products         | Enables CRUD operations for product listings.     |
| Inventory Management     | /admin/inventory        | Manages stock levels for products.                |
| Analytics               | /admin/reports          | Displays analytics and performance reports.       |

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
- Heading Size: 3xl (text-3xl)
- Body Size: Default (base font size)

### Components
- Badge: Displays status or category labels.
- Bike Image Placeholder: Placeholder for bike images.
- Button: Standard clickable button for actions.
- Card: Container for displaying product information.
- Countdown Banner: Displays time-sensitive promotions.
- Dialog: Modal for user interactions.
- Empty State: Message displayed when no content is available.
- Input: Standard input field for forms.
- Loading Spinner: Indicates loading state.
- Pagination: Controls for navigating through pages of items.
- Price Display: Formats and displays product prices.
- Select: Dropdown for selecting options.
- Skeleton: Placeholder for loading content.
- Star Rating: Displays product ratings visually.
- Textarea: Multi-line input field for user comments.

### Animations
- Hover effects: Buttons and links change color on hover.
- Transitions: Smooth fade-in for elements when loading.
- Loading states: Spinners and skeleton screens indicate loading processes.

## 📱 Responsive Design
- Mobile: Single-column layout with touch-friendly elements.
- Tablet: Two-column layout for product listings with larger images.
- Desktop: Multi-column layout with additional information visible, optimized for larger screens.