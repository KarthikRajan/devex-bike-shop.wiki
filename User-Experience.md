# User Experience

> AI-generated documentation — auto-updated on every push to main.

## 🛒 Customer Journey
The customer starts by browsing the homepage to view featured bikes and categories.  
They navigate to the bike catalog to filter and sort through available products.  
Upon selecting a product, they view detailed specifications and customer reviews.  
The customer adds the desired product to their shopping cart and adjusts the quantity.  
They proceed to the checkout page to enter delivery or pickup information and payment details.  
After completing the purchase, they receive an order confirmation with a summary of their order.  
Finally, they can track their order status through the order history page.

## 📄 Pages
| Page                        | URL                     | What It Does                                   |
|-----------------------------|-------------------------|------------------------------------------------|
| Home                        | /                       | Displays hero section, featured bikes, and categories. |
| Catalog                     | /bikes                  | Lists all bikes with filtering and sorting options. |
| Product Detail              | /bikes/[slug]          | Shows detailed specs, reviews, and images of the selected bike. |
| Shopping Cart               | /cart                   | Allows users to view and modify items in their cart. |
| Checkout                    | /checkout               | Collects delivery/pickup info and payment details. |
| Order Confirmation          | /checkout/confirmation   | Displays order summary and confirmation message. |
| Order History               | /orders                 | Lists past orders with basic details. |
| Order Detail                | /orders/[num]          | Shows detailed status timeline of a specific order. |
| Wishlist                    | /wishlist               | Displays items saved for later purchase. |
| Search Results              | /search                 | Shows results based on user search queries. |
| Customer Profile            | /account                | Allows users to manage their profile information. |
| Admin Dashboard             | /admin                  | Provides an overview of KPIs and revenue charts. |
| Product Management          | /admin/products         | Enables CRUD operations for products. |
| Inventory Management        | /admin/inventory        | Manages stock levels and product availability. |
| Analytics                   | /admin/reports          | Displays analytics and performance reports. |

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
- Body Sizes: Base - 16px, Small - 14px

### Components
- Badge: Displays status or category labels.
- Bike Image Placeholder: Placeholder for bike images.
- Button: Interactive element for actions.
- Card: Container for displaying product information.
- Countdown Banner: Displays time-sensitive promotions.
- Dialog: Modal for user interactions.
- Empty State: Message for empty lists or sections.
- Input: Field for user text input.
- Loading Spinner: Indicates loading state.
- Pagination: Controls for navigating through pages of content.
- Price Display: Shows product pricing.
- Select: Dropdown for selecting options.
- Skeleton: Placeholder for loading content.
- Star Rating: Displays product ratings.
- Textarea: Multi-line input for user text.

### Animations
- Hover effects: Buttons and links change color on hover.
- Transitions: Smooth fade-in effects for components.
- Loading states: Spinners and skeletons indicate content loading.

## 📱 Responsive Design
The app adapts seamlessly across devices:  
- Mobile: Single-column layout with touch-friendly elements.  
- Tablet: Two-column layout with larger images and additional space for content.  
- Desktop: Multi-column layout with a comprehensive view of products and information.