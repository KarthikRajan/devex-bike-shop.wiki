# User Experience

> AI-generated documentation — auto-updated on every push to main.

## 🛒 Customer Journey
The customer starts by browsing the homepage to view featured bikes and categories.  
They select a category to explore the catalog of bikes with filters and sorting options.  
Upon choosing a product, they view detailed specifications and customer reviews.  
They add the desired bike to their cart, adjusting the quantity as needed.  
At checkout, they provide delivery or pickup options, along with their address and payment information.  
After completing the purchase, they receive an order confirmation with details.  
Finally, they can track their order status through the order history page.

## 📄 Pages
| Page                      | URL                      | What It Does                                         |
|---------------------------|--------------------------|-----------------------------------------------------|
| Home                      | /                        | Displays hero section, featured bikes, and categories. |
| Catalog                   | /bikes                   | Lists bikes with filters and sorting options.       |
| Product Detail            | /bikes/[slug]           | Shows product specs, reviews, and images.          |
| Shopping Cart             | /cart                    | Allows users to view and modify their cart items.  |
| Checkout                  | /checkout                | Collects delivery/pickup info, address, and payment. |
| Order Confirmation        | /checkout/confirmation    | Confirms order details after purchase.             |
| Order History             | /orders                  | Displays a list of past orders for the customer.   |
| Order Detail              | /orders/[num]           | Shows detailed status timeline for a specific order. |
| Wishlist                  | /wishlist                | Lists items saved for later purchase.              |
| Product Search            | /search                  | Displays search results for products.               |
| Customer Profile          | /account                 | Allows users to manage their profile information.   |
| Admin Dashboard           | /admin                   | Provides KPIs and revenue charts for admin users.   |
| Product Management        | /admin/products          | Enables CRUD operations for products.               |
| Inventory Management      | /admin/inventory         | Manages stock levels for products.                  |
| Analytics Reports         | /admin/reports           | Displays analytics for business insights.           |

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
- Badge: Displays status or category labels.
- Bike Image Placeholder: Placeholder for bike images.
- Button: Standard clickable button for actions.
- Card: Container for displaying product information.
- Countdown Banner: Shows time-limited offers.
- Dialog: Modal for user confirmations or alerts.
- Empty State: Displays when there are no items to show.
- Input: Standard input fields for forms.
- Loading Spinner: Indicates loading states.
- Pagination: Navigates through multiple pages of content.
- Price Display: Formats and displays product prices.
- Select: Dropdown for choosing options.
- Skeleton: Placeholder for loading content.
- Star Rating: Displays product ratings.
- Textarea: Multi-line input for user comments.

### Animations
- Fade-in effects for page transitions.
- Hover effects on buttons and links to enhance interactivity.
- Smooth transitions for loading states and modals.

## 📱 Responsive Design
The app is fully responsive, adapting layouts for mobile, tablet, and desktop views.  
On mobile, the design stacks elements vertically for easy navigation.  
Tablet views adjust to a grid layout for better content organization.  
Desktop displays a more expansive layout with sidebars for additional navigation options.