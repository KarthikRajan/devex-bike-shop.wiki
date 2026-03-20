# User Experience

> AI-generated documentation — auto-updated on every push to main.

## 🛒 Customer Journey
1. The user browses the homepage to view featured bikes and categories.
2. The user selects a bike category to explore available products.
3. The user clicks on a specific product to view its details, specifications, and reviews.
4. The user adds the product to their shopping cart and adjusts the quantity if needed.
5. The user proceeds to checkout, selecting delivery or pickup options and entering their address and payment information.
6. The user receives an order confirmation after completing the checkout process.
7. The user can track their order status through the order history page.

## 📄 Pages
| Page                        | URL                     | What It Does                                      |
|-----------------------------|------------------------|---------------------------------------------------|
| Home                        | /                      | Displays hero section, featured bikes, and categories. |
| Catalog                     | /bikes                 | Lists bikes with filters and sorting options.     |
| Product Detail              | /bikes/[slug]          | Shows product details, specifications, and reviews. |
| Shopping Cart               | /cart                  | Manages items in the cart with quantity controls. |
| Checkout                    | /checkout              | Collects delivery/pickup, address, and payment information. |
| Order Confirmation          | /checkout/confirmation  | Displays order confirmation details.               |
| Order History               | /orders                | Lists past orders for the user.                   |
| Order Detail                | /orders/[num]          | Shows detailed status timeline for a specific order. |
| Wishlist                    | /wishlist              | Displays saved items for future purchase.         |
| Search Results              | /search                | Shows product search results based on user input. |
| Customer Profile            | /account               | Allows users to manage their profile information.  |
| Admin Dashboard             | /admin                 | Displays KPIs and revenue chart for admin users.  |
| Product Management          | /admin/products        | Enables CRUD operations for products.              |
| Inventory Management        | /admin/inventory       | Manages stock levels for products.                 |
| Analytics                   | /admin/reports         | Displays analytics and reports for the admin.      |

## 🎨 Design System
### Colors
- Primary: Dark - #0f0f1a
- Accent: Amber - #f59e0b
- Accent Hover: #d97706
- Accent Light: #fbbf24
- Muted: #94a3b8

### Typography
- Font Family: Inter, system-ui, sans-serif
- Heading Sizes: 3xl for section headings, lg for subheadings
- Body Sizes: Standard body text size

### Components
- Badge: Displays status or category labels.
- Bike Image Placeholder: Placeholder for bike images.
- Button: Clickable element for actions.
- Card: Displays grouped content.
- Countdown Banner: Shows time-limited offers.
- Dialog: Modal for user interactions.
- Empty State: Displays when no content is available.
- Input: For user text entry.
- Loading Spinner: Indicates loading state.
- Pagination: Navigates through multiple pages of content.
- Price Display: Shows product pricing.
- Select: Dropdown for selecting options.
- Skeleton: Placeholder for loading content.
- Star Rating: Displays product ratings.
- Textarea: For larger text input.

### Animations
- Hover effects on buttons and links for visual feedback.
- Fade-in transitions for content loading and page navigation.
- Loading states indicated by spinners and skeletons.

## 📱 Responsive Design
- Mobile: Single-column layout with touch-friendly elements.
- Tablet: Two-column layout for product listings and larger touch targets.
- Desktop: Multi-column layout with more information displayed simultaneously.