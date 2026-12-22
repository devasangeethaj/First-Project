### 1. P0 — MVP (Must Have to Browse, Buy & Manage Inventory)

| Done | Feature | Role | Core User Story | Key Edge Cases to Watch Out For |
| --- | --- | --- | --- | --- |
| [ ] | **Catalog & Filtering** | Guest, Customer | As a parent, I want to browse toys by category, price, and availability so that I can quickly find suitable options. | Out-of-stock toys should remain visible with an unavailable state rather than returning 404s; paginate large queries. |
| [ ] | **Product Detail Page (PDP)** | Guest, Customer | As a parent, I want to view images, price, specs, and stock count so that I can decide whether to buy a toy. | Broken/missing image fallback; archived or invalid product slug handling. |
| [ ] | **Auth & User Profile** | Customer | As a buyer, I want to sign up, log in, and save shipping addresses so that checkout is fast. | Duplicate email registration; expired JWT refresh flow without losing in-progress checkout form state. |
| [ ] | **Persistent Cart** | Guest, Customer | As a shopper, I want to add, remove, and update item quantities across page reloads so that I don't lose my selections. | **Guest-to-user cart merge on login** (sum duplicate items without exceeding stock); capping quantity at `stock_quantity`. |
| [ ] | **Checkout & Payments** | Customer | As a buyer, I want to place an order, choose a shipping address, and pay securely so that I receive my toys. | **Stock race condition** (two users buying the last unit—use `SELECT ... FOR UPDATE`); idempotency key for double-clicks; failed/cancelled webhook rollback. |
| [ ] | **Order History & Tracking** | Customer | As a buyer, I want to view past orders and current delivery status so that I can track my purchases. | **Price & title snapshotting** in `order_items` so later catalog edits never change historical receipts. |
| [ ] | **Admin Inventory & Orders** | Admin | As a store owner, I want to add/edit/archive toys, upload images, adjust stock, and update order status so that I can run the store. | Soft-delete (`is_archived = TRUE`) instead of hard-deleting products linked to past orders; enforce `IsAdminUser` on all admin routes. |

---

### 2. P1 — Kid-Store Differentiators (Add After Core Flow Works)

| Done | Feature | Role | Core User Story | Key Edge Cases to Watch Out For |
| --- | --- | --- | --- | --- |
| [ ] | **Age-Band & Skill Filters** | Guest, Customer | As a parent, I want to filter toys by age (`0–2`, `3–5`, `6–8`, `9–12+`) and type (STEM, Montessori) so that I pick developmentally right toys. | Toys spanning multiple age bands require a many-to-many join table (`product_age_groups`), not a single column. |
| [ ] | **Safety & Material Tags** | Guest, Customer | As a parent, I want to see safety badges (`BPA-Free`, `Non-Toxic`, `Choking Hazard`) on cards and PDPs so that I know the toy is safe. | Mandatory display of choking-hazard warning whenever `has_choking_hazard` is true or `min_age < 3`. |
| [ ] | **Gift Wrap & Personal Note** | Customer | As a gift buyer, I want to add gift wrapping and a short message card at checkout so that I can ship gifts directly. | Character limit validation on `gift_message` (e.g., max 300 chars); freeze `gift_wrap_fee` inside the order snapshot. |
| [ ] | **Search & Autocomplete** | Guest, Customer | As a shopper, I want to search by toy name, brand, or keyword with instant suggestions so that I find items fast. | Empty/whitespace query handling, special character escaping, and debounced API requests on the React frontend. |
| [ ] | **Wishlists** | Customer | As a parent, I want to save favorite toys for later so that I can revisit them for birthdays or holidays. | Prevent duplicate wishlist entries; handle archived or out-of-stock toys gracefully inside the saved list. |
| [ ] | **Verified Parent Reviews** | Customer | As a parent, I want to read and leave ratings on purchased toys so that I can trust product quality. | Restrict posting to users with a `DELIVERED` order containing that product; enforce 1 review per user per toy. |

---

### 3. P2 — Post-Launch (Park These for Later)

| Done | Feature | Role | Core User Story | Key Edge Cases to Watch Out For |
| --- | --- | --- | --- | --- |
| [ ] | **Toy Bundles & Gift Sets** | Customer, Admin | As a buyer, I want to purchase curated starter packs at a discount so that gifting is effortless. | Deducting stock from every individual SKU inside the bundle atomically on checkout. |
| [ ] | **Shareable Gift Registries** | Customer | As a parent, I want to share a birthday wishlist link so that family members don't buy duplicate toys. | Marking an item as "purchased" immediately upon payment confirmation to prevent double-gifting. |
| [ ] | **Abandoned-Cart Nudges** | System | As a store owner, I want automated reminders sent for idle carts so that I recover lost sales. | Skipping reminders if the user already purchased the item or if the toy is now out of stock. |
| [ ] | **Returns & Refunds Portal** | Customer, Admin | As a buyer, I want to request a return or refund on a delivered order so that issues are resolved quickly. | Preventing duplicate refund requests and handling partial-order refunds vs. full-order refunds. |



<br>
<br>
<br>
<br>
---

### 1. Backend Django App Breakdown

Keep Django apps focused on bounded domains so business logic doesn't leak into views or serializers.

| App | Owns (Responsibilities) | Must NOT Own |
| --- | --- | --- |
| **`accounts`** | Custom user model (`role`, email verification), JWT auth/refresh, password reset, saved shipping `addresses`, `IsAdminUser` / role helpers. | Cart math, checkout pricing, order state transitions, payment signatures. |
| **`catalog`** | `categories`, `age_groups`, `products`, `product_images`, `product_age_groups`, search/filtering, safety-tag metadata, verified `reviews` (after delivery check). | Direct stock deduction during checkout, payment webhooks, cart merging. |
| **`inventory`** | `product_variants` (SKU, price, `stock_quantity`), atomic stock reservation/release (`SELECT ... FOR UPDATE`), low-stock queries, admin stock adjustments. | Public marketing copy, user auth, gateway-specific payment callbacks. |
| **`cart`** | Persistent `carts` (guest `session_key` or `user_id`), `cart_items`, quantity caps against available stock, guest-to-user cart merge service. | Creating final `orders`, charging payment gateways, freezing historical receipts. |
| **`orders`** | Order creation orchestrator, idempotency keys, `gift_wrap_fee` & `gift_message` rules, snapshotting `order_items` and `shipping_address_snapshot`, fulfillment status transitions. | Raw gateway SDK calls, password hashing, browsing/search endpoints. |
| **`payments`** | Gateway order/intent creation, webhook signature verification, `payments` ledger, idempotent `captured`/`failed`/`refunded` event handling. | Owning product catalog CRUD or deciding cart item quantities. |

---

### 2. Frontend React (Vite) Folder Structure

Organize by **feature** so storefront and admin code stay modular as you add P1 features (age filters, gift wrap, wishlists, reviews):

```text
src/
├── app/
│   ├── router.tsx              # Public, protected customer, and /admin route guards
│   ├── providers.tsx           # Auth, Cart, Toast, QueryClient wrappers
│   └── layout/                 # StorefrontShell, AuthShell, AdminShell
├── features/
│   ├── auth/                   # Login, SignUp, ForgotPassword, token refresh hooks
│   ├── catalog/                # PLP, PDP, age/safety filter chips, search, reviews
│   ├── cart/                   # CartDrawer, CartPage, quantity steppers, merge trigger
│   ├── checkout/               # Shipping selector, gift wrap/note form, payment launch
│   ├── account/                # Profile, addresses, wishlist, order history
│   └── admin/                  # KPI cards, toy CRUD/archive, stock table, order status
├── components/                 # Shared UI (Button, Badge, Modal, SafetyTag, Stepper)
├── services/
│   ├── apiClient.ts            # Axios/fetch wrapper + auth header + 401 refresh queue
│   └── endpoints.ts            # Typed API path constants
├── hooks/                      # Cross-feature hooks (useDebounce, useDisclosure)
├── types/                      # Shared DTOs (Product, Cart, Order, User)
└── utils/                      # Currency formatting, error normalizers, storage helpers

```

---

### 3. Dependency Rules (Preventing Circular Imports)

* **One-way domain flow:** `orders` may call `inventory` (to lock/deduct stock) and `cart` (to read/clear items), and `payments` may emit/trigger an `orders` confirmation service—**never** let `catalog` or `cart` import `orders` views or serializers.
* **Service/selector boundaries:** Put cross-app writes inside explicit `services.py` or `selectors.py` modules (e.g., `inventory.services.reserve_stock()`), keeping `models.py` free of orchestration calls to sibling apps.
* **Shared contracts live low:** Put enums/constants (order statuses, payment states) in a neutral `common/` or `core/` module so apps don't import each other just for choices.
* **Frontend isolation:** Features may import from `components/`, `services/`, `hooks/`, `types/`, and `utils/`, and communicate across features via URL state, React context/query cache, or thin callbacks—never deep-importing another feature's internal components.

---

### 4. Guest-to-User Cart Merge on Login

When a guest shops before signing in, the frontend keeps a guest cart identifier (cookie/session key or local draft synced to a `session_key` cart), and upon successful login `POST /api/v1/auth/login/` (or a dedicated merge call) runs a single database transaction in `cart.services.merge_carts()`: it fetches both the guest cart and the user's existing cart, iterates through `cart_items` by `variant_id`, sums quantities when a variant already exists in both, clamps the final quantity to the variant's active `stock_quantity` (surfacing any clamped/unavailable items as a UI notice), moves remaining unique items to the user cart, and deletes/marks the guest cart merged so duplicates never reappear.
