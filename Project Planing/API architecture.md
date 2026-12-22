Here is the REST API contract for **WonderBlock**, aligned with your **Django REST Framework (DRF)** apps (`accounts`, `catalog`, `cart`, `orders`, `payments`, `inventory`), your PostgreSQL schema, and your React (Vite) storefront/admin flows.

---

### 1. Auth & Users (`accounts`)

#### `POST /api/v1/auth/register/`

* **Permission:** Public
* **Request body:** `{"email": "parent@example.com", "password": "StrongPassword123!", "full_name": "Meera Nair", "phone": "+919876543210"}`
* **Success (`201 Created`):** `{"id": "uuid", "email": "parent@example.com", "full_name": "Meera Nair", "role": "customer", "message": "Registration successful"}`
* **Errors:** `400` (duplicate email / weak password)

#### `POST /api/v1/auth/login/`

* **Permission:** Public
* **Request body:** `{"email": "parent@example.com", "password": "StrongPassword123!", "guest_cart_session_key": "sess_abc123"}`
* **Success (`200 OK`):** `{"access": "<jwt>", "refresh": "<jwt>", "user": {"id": "uuid", "role": "customer"}, "cart_merge_warnings": []}`
* **Errors:** `400` (missing fields), `401` (invalid credentials)

#### `POST /api/v1/auth/token/refresh/`

* **Permission:** Public (valid refresh token)
* **Request body:** `{"refresh": "<jwt>"}`
* **Success (`200 OK`):** `{"access": "<new_jwt>"}`
* **Errors:** `400` (malformed token), `401` (expired/blacklisted refresh token)

#### `POST /api/v1/auth/password-reset/`

* **Permission:** Public
* **Request body:** `{"email": "parent@example.com"}`
* **Success (`200 OK`):** `{"detail": "If an account exists, a reset link has been sent."}`
* **Errors:** `400` (invalid email format)

#### `GET /api/v1/users/me/` & `PATCH /api/v1/users/me/`

* **Permission:** Authenticated
* **Request body (`PATCH`):** `{"full_name": "Meera Menon", "phone": "+919876543211"}`
* **Success (`200 OK`):** `{"id": "uuid", "email": "parent@example.com", "full_name": "Meera Menon", "role": "customer"}`
* **Errors:** `400` (validation error), `401` (unauthenticated)

#### `GET /api/v1/users/me/addresses/` & `POST /api/v1/users/me/addresses/`

* **Permission:** Authenticated
* **Request body (`POST`):** `{"label": "Home", "recipient_name": "Meera Menon", "phone": "+919876543211", "line_1": "14 MG Road", "city": "Kochi", "state": "Kerala", "postal_code": "682016", "is_default": true}`
* **Success (`201 Created`):** `{"id": "uuid", "label": "Home", "is_default": true}`
* **Errors:** `400` (missing postal code/phone), `401` (unauthenticated)

---

### 2. Catalog (`catalog`)

#### `GET /api/v1/products/`

* **Permission:** Public
* **Query params:** `?category=wooden-toys&age_group=3-5&min_price=500&max_price=2500&in_stock=true&safety_tag=BPA-Free&q=blocks&page=1&page_size=12`
* **Success (`200 OK`):**
```json
{
  "count": 24,
  "next": "/api/v1/products/?page=2",
  "previous": null,
  "results": [
    {
      "id": "uuid",
      "slug": "magnetic-wooden-building-tiles-64",
      "title": "Magnetic Wooden Building Tiles (64 Pieces)",
      "age_groups": ["3-5", "6-8"],
      "safety_tags": ["BPA-Free", "Non-Toxic"],
      "has_choking_hazard": true,
      "starting_price": "1499.00",
      "in_stock": true,
      "primary_image": "https://cdn.example.com/tiles.jpg"
    }
  ]
}

```


* **Errors:** `400` (invalid filter type, e.g., non-numeric price)

#### `GET /api/v1/products/{slug}/`

* **Permission:** Public
* **Success (`200 OK`):** Full product payload with `images`, `variants` (each having `id`, `sku`, `variant_name`, `price`, `stock_quantity`), `dimensions`, and `average_rating`.
* **Errors:** `404` (not found or archived)

#### `GET /api/v1/categories/` & `GET /api/v1/age-groups/`

* **Permission:** Public
* **Success (`200 OK`):** `[{"id": "uuid", "name": "Wooden Toys", "slug": "wooden-toys", "children": []}]`
* **Errors:** `401` / `403` (not applicable for public read)

#### `GET /api/v1/products/{slug}/reviews/` & `POST /api/v1/products/{slug}/reviews/`

* **Permission:** Public (`GET`), Authenticated + delivered order check (`POST`)
* **Request body (`POST`):** `{"order_id": "uuid", "rating": 5, "comment": "Smooth edges, my 4-year-old plays daily."}`
* **Success (`201 Created`):** `{"id": "uuid", "rating": 5, "verified_purchase": true}`
* **Errors:** `400` (rating outside 1–5 or duplicate review), `401` (unauthenticated), `403` (no delivered order for product), `404` (product not found)

---

### 3. Cart (`cart`)

Pass `X-Cart-Session: <session_key>` header for guests; use `Authorization: Bearer <access>` for authenticated users.

#### `GET /api/v1/cart/`

* **Permission:** Public (guest session) or Authenticated
* **Success (`200 OK`):** `{"id": "uuid", "items": [{"id": "uuid", "variant_id": "uuid", "title": "Magnetic Tiles", "unit_price": "1499.00", "quantity": 2, "stock_quantity": 9, "line_total": "2998.00"}], "subtotal": "2998.00"}`
* **Errors:** `401` (invalid token if header sent)

#### `POST /api/v1/cart/items/`

* **Permission:** Public (guest session) or Authenticated
* **Request body:** `{"variant_id": "uuid", "quantity": 1}`
* **Success (`201 Created`):** Updated cart payload with item count and subtotal.
* **Errors:** `400` (quantity less than 1), `404` (variant not found), `409` (requested quantity exceeds `stock_quantity`)

#### `PATCH /api/v1/cart/items/{item_id}/` & `DELETE /api/v1/cart/items/{item_id}/`

* **Permission:** Public (guest session) or Authenticated
* **Request body (`PATCH`):** `{"quantity": 3}`
* **Success (`200 OK` / `204 No Content`):** Updated cart (`PATCH`) or empty response (`DELETE`).
* **Errors:** `400`, `404` (cart item not in caller's cart), `409` (insufficient stock)

#### `POST /api/v1/cart/merge/`

* **Permission:** Authenticated
* **Request body:** `{"session_key": "sess_abc123"}`
* **Success (`200 OK`):** `{"cart": {"id": "uuid", "subtotal": "2998.00"}, "warnings": ["Quantity for SKU WB-TILE-64 adjusted from 5 to 2 due to stock."]}`
* **Errors:** `400` (missing `session_key`), `401` (unauthenticated)

---

### 4. Checkout & Orders (`orders`)

#### `POST /api/v1/orders/checkout/`

* **Permission:** Authenticated
* **Headers:** `Idempotency-Key: <unique-uuid-per-attempt>`
* **Request body:** `{"shipping_address_id": "uuid", "gift_wrap_enabled": true, "gift_message": "Happy 5th birthday, Aarav!"}`
* **Success (`201 Created`):** `{"id": "uuid", "order_number": "WB-2026-000142", "status": "pending", "subtotal": "2998.00", "gift_wrap_fee": "99.00", "total_amount": "3097.00"}`
* **Errors:** `400` (empty cart / invalid address / gift message over 300 chars), `401`, `404` (address not found), `409` (stock race condition / insufficient inventory—transaction rolled back)

#### `GET /api/v1/orders/` & `GET /api/v1/orders/{order_number}/`

* **Permission:** Authenticated (owner only; Admin sees all)
* **Success (`200 OK`):** Order details including `shipping_address_snapshot` and `order_items` (`product_title_snapshot`, `unit_price_snapshot`).
* **Errors:** `401`, `403` (viewing another user's order), `404`

#### `POST /api/v1/orders/{order_number}/cancel/`

* **Permission:** Authenticated (owner while `pending`)
* **Success (`200 OK`):** `{"order_number": "WB-2026-000142", "status": "cancelled", "stock_released": true}`
* **Errors:** `400` (cannot cancel already shipped/delivered order), `401`, `403`, `404`

---

### 5. Payments (`payments`)

#### `POST /api/v1/payments/create-intent/`

* **Permission:** Authenticated (order owner)
* **Request body:** `{"order_id": "uuid", "provider": "razorpay"}`
* **Success (`201 Created`):** `{"payment_id": "uuid", "provider": "razorpay", "provider_order_id": "order_xyz", "amount": "3097.00", "currency": "INR"}`
* **Errors:** `400` (order already paid or cancelled), `401`, `403`, `404`

#### `POST /api/v1/payments/webhook/{provider}/`

* **Permission:** Public (verified via HMAC/gateway signature header, not JWT)
* **Headers:** `X-Razorpay-Signature: <signature>`
* **Request body:** Raw gateway webhook JSON (`payment.captured`, `payment.failed`, `refund.processed`).
* **Success (`200 OK`):** `{"received": true, "idempotent": false}`
* **Errors:** `400` (invalid JSON or missing/invalid signature), `404` (unknown provider)

---

### 6. Admin Inventory & Orders (`inventory` + `orders`)

#### `GET /api/v1/admin/products/` & `POST /api/v1/admin/products/`

* **Permission:** Admin (`IsAdminUser` / `role == 'admin'`)
* **Request body (`POST`):** `{"category_id": "uuid", "age_group_ids": ["uuid"], "title": "Montessori Shape Sorter", "slug": "montessori-shape-sorter", "safety_tags": ["Non-Toxic"], "has_choking_hazard": false, "variants": [{"sku": "WB-SHAPE-01", "variant_name": "Standard", "price": "1199.00", "stock_quantity": 25}]}`
* **Success (`201 Created`):** Created product with variants.
* **Errors:** `400` (duplicate SKU), `401`, `403` (non-admin)

#### `PATCH /api/v1/admin/products/{id}/` & `POST /api/v1/admin/products/{id}/archive/`

* **Permission:** Admin
* **Success (`200 OK`):** `{"id": "uuid", "is_archived": true}`
* **Errors:** `400`, `401`, `403`, `404`

#### `PATCH /api/v1/admin/variants/{variant_id}/stock/`

* **Permission:** Admin
* **Request body:** `{"stock_quantity": 40, "reason": "Restock batch #12"}`
* **Success (`200 OK`):** `{"variant_id": "uuid", "stock_quantity": 40}`
* **Errors:** `400` (negative stock), `401`, `403`, `404`

#### `PATCH /api/v1/admin/orders/{order_number}/status/`

* **Permission:** Admin
* **Request body:** `{"status": "shipped", "tracking_number": "AWB998877"}`
* **Success (`200 OK`):** `{"order_number": "WB-2026-000142", "status": "shipped"}`
* **Errors:** `400` (invalid state transition, e.g., `pending` straight to `delivered`), `401`, `403`, `404`

---

### 7. Standard DRF Conventions

* **Pagination:** Use `PageNumberPagination` (`PAGE_SIZE = 12`, `page_size_query_param = "page_size"`, max `100`) returning `count`, `next`, `previous`, and `results`.
* **Filtering & Search:** Pair `django-filter` (`FilterSet` for `category`, `age_group`, `safety_tag`, `min_price`, `max_price`, `in_stock`) with DRF `SearchFilter` (`?q=`) and `OrderingFilter` (`?ordering=price,-created_at`).
* **Unified Error Format:** Normalize DRF exception responses into:
```json
{
  "error": {
    "code": "INSUFFICIENT_STOCK",
    "message": "Only 1 unit left for Magnetic Wooden Building Tiles.",
    "fields": {"quantity": ["Exceeds available stock."]}
  }
}

```


* **JWT Authentication:** Use `djangorestframework-simplejwt` with `Authorization: Bearer <access>` headers, short-lived access tokens (e.g., 15–60 min), rotating refresh tokens with blacklisting, and a React Axios/fetch interceptor that queues concurrent `401` requests during a single refresh call.
