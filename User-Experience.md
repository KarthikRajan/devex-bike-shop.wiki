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
| Catalog                   | /bikes                   | Lists bikes with filtering and sorting options.   |
| Product Detail            | /bikes/[slug]           | Shows product specifications, reviews, and images. |
| Shopping Cart             | /cart                    | Allows users to view and modify items in their cart. |
| Checkout                  | /checkout                | Collects delivery/pickup information and payment details. |
| Order Confirmation        | /checkout/confirmation    | Displays order confirmation details.               |
| Order History             | /orders                  | Lists past orders for the user.                   |
| Order Detail              | /orders/[num]           | Shows detailed status timeline of a specific order. |
| Wishlist                  | /wishlist                | Displays saved items for future purchase.         |
| Search Results            | /search                  | Shows product search results based on user input. |
| Customer Profile          | /account                 | Allows users to manage their profile information.  |
| Admin Dashboard           | /admin                   | Displays KPIs and revenue chart for admin users.  |
| Product Management        | /admin/products          | Enables CRUD operations for products.              |
| Inventory Management      | /admin/inventory         | Allows stock management for products.              |
| Analytics Reports         | /admin/reports           | Displays analytics and reports for admin users.    |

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
- Heading Sizes: 3xl for section headings
- Body Sizes: lg for section subheadings

### Components
- Badge: Displays status or category labels.
- Bike Image Placeholder: Placeholder for bike images.
- Button: Standard clickable button for actions.
- Card: Container for displaying product information.
- Countdown Banner: Displays time-sensitive promotions.
- Dialog: Modal for user interactions.
- Empty State: Message displayed when no items are available.
- Input: Standard input field for forms.
- Loading Spinner: Indicates loading state.
- Pagination: Controls for navigating through multiple pages.
- Price Display: Formats and displays product prices.
- Select: Dropdown for selecting options.
- Skeleton: Placeholder for loading content.
- Star Rating: Displays product ratings visually.
- Textarea: Multi-line input for user comments.

### Animations
- Fade-in effect for page transitions.
- Hover effects on buttons and links for interactivity.
- Smooth transitions for loading states and modals.

## 📱 Responsive Design
- Mobile: Single-column layout with touch-friendly elements.
- Tablet: Two-column layout for product listings and details.
- Desktop: Multi-column layout for enhanced browsing experience with larger images and more information displayed.