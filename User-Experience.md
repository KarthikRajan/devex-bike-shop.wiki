# User Experience

> AI-generated documentation — auto-updated on every push to main.

## 🛒 Customer Journey
The customer starts by browsing the homepage to view featured bikes and categories. They select a category to explore the catalog of bikes with filters and sorting options. Upon choosing a specific product, they view detailed specifications and customer reviews. After adding the product to their cart, they proceed to the checkout page to enter delivery or pickup information and payment details. Once the order is confirmed, they receive a confirmation message and can track their order status through their account.

## 📄 Pages
| Page                       | URL                      | What It Does                                      |
|---------------------------|--------------------------|---------------------------------------------------|
| Home                      | /                        | Displays hero section, featured bikes, and categories. |
| Catalog                   | /bikes                   | Lists all bikes with filters and sorting options. |
| Product Detail            | /bikes/[slug]           | Shows product specifications, reviews, and images. |
| Shopping Cart             | /cart                    | Allows users to view and modify items in their cart. |
| Checkout                  | /checkout                | Collects delivery/pickup info and payment details. |
| Order Confirmation        | /checkout/confirmation    | Displays order confirmation and summary.          |
| Order History             | /orders                  | Lists past orders for the user.                   |
| Order Detail              | /orders/[num]           | Shows detailed status timeline of a specific order. |
| Wishlist                  | /wishlist                | Displays saved items for future consideration.    |
| Product Search            | /search                  | Shows search results for products based on user input. |
| Customer Profile          | /account                 | Allows users to manage their profile and settings. |
| Admin Dashboard           | /admin                   | Provides KPIs and revenue charts for admin users. |
| Product Management        | /admin/products          | Enables CRUD operations for product management.   |
| Inventory Management      | /admin/inventory         | Manages stock levels and inventory details.       |
| Analytics Reports         | /admin/reports           | Displays analytics and reports for admin users.   |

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
- Heading Size: 3xl for section headings
- Body Size: lg for section subheadings

### Components
- Badge: Displays status or category labels.
- Bike Image Placeholder: Placeholder for bike images.
- Button: Interactive element for actions.
- Card: Displays product or informational content.
- Countdown Banner: Shows limited-time offers.
- Dialog: Modal for user interactions.
- Empty State: Message for empty lists or sections.
- Input: Field for user data entry.
- Loading Spinner: Indicates loading state.
- Pagination: Navigates through multiple pages of content.
- Price Display: Shows product pricing.
- Select: Dropdown for options.
- Skeleton: Placeholder for loading content.
- Star Rating: Displays product ratings.
- Textarea: Field for multi-line user input.

### Animations
- Hover effects: Subtle color changes on buttons and links.
- Transitions: Smooth fade-in effects for elements.
- Loading states: Spinner animation during data fetching.

## 📱 Responsive Design
The app adapts to mobile, tablet, and desktop views by utilizing a fluid layout with Tailwind CSS classes. On mobile, the navigation collapses into a hamburger menu, while on larger screens, the layout expands to show more content side by side. The design maintains usability and aesthetics across all devices, ensuring a seamless shopping experience.