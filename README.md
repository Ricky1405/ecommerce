
Prompt -1
Create utilities and final features: (1) src/utils/Validator/rule/index.js: validation rules (email regex, password strength, required fields, min/max length) used in forms (2) src/modules/mediaQuery/index.js: breakpoint constants (mobile: 768px, tablet: 1024px) and custom hooks for responsive design (3) public/stylesheets: style.css (main styles with CSS variables for colors, typography, grid layouts), responsive.css (media queries for mobile/tablet) (4) Update MobileMenu to show/hide based on screen width, Category page to show/hide Filter sidebar on mobile (5) Add loading spinners, error messages, empty states throughout. 
Ensure all images load from src/assets/images.

Prompt-2
Create RESTful API routes for the e-commerce backend: (1) User routes in routes/users.js: POST /register (with bcrypt hashing), POST /login (returns JWT), GET /profile (protected) (2) Product routes: GET /products (with filtering, pagination), GET /products/:id, POST /products (admin), PUT/DELETE /products/:id (3) Cart routes in modules/Cart.js: GET /cart (protected), POST /cart/add, PUT /cart/update, DELETE /cart/remove (4) Category/Department routes: 
GET /categories, GET /departments with proper error handling and validation. Main route handler in routes/index.js.

Prompt-3
reate React Redux architecture: (1) Redux store in src/redux/store/index.js with thunk middleware (2) Actions: cartAction.js (addToCart, removeFromCart, updateCart, fetchCart), productAction.js (fetchProducts, fetchSingleProduct, filterProducts), LoginAction.js (login, logout), RegisterAction.js (register), DepartmentAction.js, variantsAction.js (3) Reducers: cartReducer.js (manages cart state), productReducer.js (products array, loading, error), LoginReducer.js (user, token, isAuthenticated), RegisterReducer.js, DepartmentReducer.js, variantsReducer.js 
(4) Combine all reducers in reducers/index.js. Each action should call backend API using axios/fetch with proper error handling.

Prompt-4
Create reusable React components in src/components: (1) NavBar folder: NavBar.js (desktop nav with logo, links, cart icon), NavBarContainer.js (connects to Redux for cart count), TopNavBar.js (top banner with contact/links), MobileMenu component (hamburger menu) (2) LoginRegisterModal folder: index.js (modal wrapper), LoginForm.js (email, password fields with validation), RegisterForm.js (name, email, password, confirm password) - connects to Redux actions (3) Footer/index.js (footer with links, social media, copyright), Heading/index.js (reusable styled heading), 
LoadingButton/index.js (button with loading spinner state). Style with modern CSS.

Prompt-5
Create homepage components in src/components: (1) HomeBanner/index.js: image slider/carousel with 3 banners (slider_1.jpg, slider_2.jpg, slider_3.jpg) using React state, auto-play, navigation dots (2) Advertisement/index.js: promotional banner section with image and CTA button (3) Benefit/index.js: grid showing 3-4 store benefits (free shipping, 24/7 support, etc.) with icons (4) CategoryBanner/CategoryBanner.js: hero banner for category pages with breadcrumb 
(5) HomeCartView/index.js: mini cart preview showing cart items count, connect to Redux cart state. All components should be responsive.

Prompt-6
Create product-related components: (1) Products component folder with product card displaying image, name, price, "Add to Cart" button (2) HorizontalFilter/index.js: horizontal filter bar with category chips, price range, sort options - updates URL params and dispatches Redux filter actions (3) Category/components/Filter.js: vertical sidebar filter with checkboxes for categories, departments, price ranges, brands - generates filter strings using utils/generateFilterString.js 
(4) All components connect to Redux to fetch/filter products and show loading states.

Prompt-7
Create main view pages in src/views: (1) Home folder: Home.js (layout with HomeBanner, Advertisement, Benefit, featured products grid), HomeContainer.js (connects to Redux, fetches initial data on mount) (2) Category folder: Category.js (displays filtered products grid, pagination, Filter sidebar, HorizontalFilter), CategoryContainer.js (connects Redux, handles filter changes, fetches products based on filters), use utils/generateFilterString.js for dynamic filtering 
(3) Both views should have BaseLayout wrapper showing NavBar, content, Footer.

Prompt-8
Create shopping views in src/views: (1) Cart folder: Cart.js (displays cart items table with quantity controls, subtotal, tax calculation using utils/CalculateTax.js, checkout button), CartContainer.js (connects Redux cart state), CartItem.js (individual cart row with image, name, price, quantity +/- buttons, remove button) (2) Product folder: SingleProduct.js (product images, description, price, variant selector for size/color, add to cart button, related products), SingleProductContainer.js (fetches product by ID from URL params, connects Redux).
Include PayPal button integration on Cart page.

Prompt-9
Create routing system in src/routes: (1) index.js: main router with React Router, defines all routes (/, /category/:id, /product/:id, /cart, /login, /register) (2) HomeRoutes.js: public routes configuration (3) PrivateRoutes.js: protected route wrapper component checking Redux auth state, redirects to login if not authenticated, wraps cart and checkout routes (4) src/modules/Auth/index.js: authentication utilities (check token, decode JWT, auto-login from localStorage) 
(5) Update LoginAction to store JWT in localStorage and set auth header for API calls.
