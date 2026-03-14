# User Experience

> AI-generated documentation — auto-updated on every push to main.

## 🛒 Customer Journey
The customer begins by browsing the homepage to view featured bikes and categories. They select a category to explore the available bikes. After finding a product of interest, they view its details, specifications, and reviews. The customer adds the product to their shopping cart and proceeds to checkout. They enter their delivery or pickup information and complete the payment process. After confirming their order, they receive a confirmation message and can track their order status in their account.

## 📄 Pages
| Page                       | URL                     | What It Does                                      |
|---------------------------|-------------------------|---------------------------------------------------|
| Home                      | /                       | Displays hero section, featured bikes, and categories. |
| Catalog                   | /bikes                  | Lists all bikes with filters and sorting options. |
| Product Detail            | /bikes/[slug]           | Shows product details, specifications, and reviews. |
| Shopping Cart             | /cart                   | Allows users to view and modify their cart items. |
| Checkout                  | /checkout               | Collects delivery/pickup information and payment details. |
| Order Confirmation        | /checkout/confirmation   | Displays order confirmation details after purchase. |
| Order History             | /orders                 | Lists past orders for the customer.               |
| Order Detail              | /orders/[num]           | Shows detailed status timeline for a specific order. |
| Wishlist                  | /wishlist               | Displays saved items for later purchase.          |
| Search Results            | /search                 | Shows product search results based on user queries. |
| Customer Profile          | /account                | Allows users to manage their profile information.  |
| Admin Dashboard           | /admin                  | Displays KPIs and revenue charts for admin users.  |
| Product Management        | /admin/products         | Enables CRUD operations for product management.    |
| Inventory Management      | /admin/inventory        | Manages stock levels for products.                 |
| Analytics Reports         | /admin/reports          | Provides analytics and insights for the admin.     |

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
- Heading Sizes: 3xl for section headings, lg for subheadings
- Body Sizes: Standard body text size

### Components
- Badge: Displays status or count.
- Bike Image Placeholder: Placeholder for bike images.
- Button: Standard clickable button.
- Card: Displays product or content in a card format.
- Countdown Banner: Shows time-limited offers.
- Dialog: Modal for user interactions.
- Empty State: Indicates no content available.
- Input: Standard input field for forms.
- Loading Spinner: Indicates loading state.
- Pagination: Navigates through multiple pages of content.
- Price Display: Shows product pricing.
- Select: Dropdown for selecting options.
- Skeleton: Placeholder for loading content.
- Star Rating: Displays product ratings.
- Textarea: Multi-line input for user comments.

### Animations
- Fade-in effects for page transitions.
- Hover effects on buttons and links to enhance interactivity.
- Smooth transitions for loading states, such as spinners and skeletons.

## 📱 Responsive Design
The app is designed to adapt seamlessly across mobile, tablet, and desktop devices, ensuring an optimal viewing experience. On mobile, the layout stacks vertically with touch-friendly elements. On tablet, the layout adjusts to utilize more screen space while maintaining usability. On desktop, the design expands to show additional content and features in a grid or multi-column format.