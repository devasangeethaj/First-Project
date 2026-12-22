# WonderBlock — PostgreSQL Database Design

This document defines the normalized relational PostgreSQL schema for **WonderBlock**, an online kids' toy store. It covers all **P0 (MVP)** and **P1 (Storefront Differentiators)** features, including age-band filtering, safety tags, product variants, guest-to-user cart merging, gift wrapping, price snapshotting, and verified parent reviews.

---

## 1. Entity-Relationship (ER) Diagram

Paste this Mermaid block into **mermaid.live**, Notion, Obsidian, or GitHub Markdown to view or export the diagram:

```mermaid
erDiagram
    users ||--o{ addresses : "has"
    users ||--o| carts : "owns"
    users ||--o{ orders : "places"
    users ||--o{ reviews : "writes"

    categories ||--o{ categories : "parent_of"
    categories ||--o{ products : "categorizes"

    products ||--o{ product_age_groups : "suitable_for"
    age_groups ||--o{ product_age_groups : "maps_to"

    products ||--o{ product_images : "displays"
    products ||--o{ product_variants : "has_variants"

    carts ||--o{ cart_items : "contains"
    product_variants ||--o{ cart_items : "added_as"

    orders ||--o{ order_items : "contains"
    product_variants ||--o{ order_items : "referenced_by"
    orders ||--o{ payments : "paid_by"
    addresses ||--o{ orders : "ships_to"

    products ||--o{ reviews : "reviewed_in"
    orders ||--o{ reviews : "verifies"
```

---

## 2. Table Definitions & Constraints

### A. Accounts & Addresses

#### `users`
| Column | Type | Constraints | Notes |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PRIMARY KEY DEFAULT gen_random_uuid()` | Unique user identifier |
| `email` | `VARCHAR(255)` | `NOT NULL UNIQUE` | Login email |
| `password_hash` | `TEXT` | `NOT NULL` | Managed by Django auth |
| `full_name` | `VARCHAR(150)` | `NOT NULL` | Display name |
| `phone` | `VARCHAR(20)` | | Optional contact number |
| `role` | `VARCHAR(20)` | `NOT NULL DEFAULT 'customer' CHECK (role IN ('customer', 'admin'))` | Role-based access control |
| `is_active` | `BOOLEAN` | `NOT NULL DEFAULT TRUE` | Account status |
| `is_email_verified` | `BOOLEAN` | `NOT NULL DEFAULT FALSE` | Email verification flag |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL DEFAULT NOW()` | |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL DEFAULT NOW()` | |

#### `addresses` (1:N with `users`)
| Column | Type | Constraints | Notes |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PRIMARY KEY DEFAULT gen_random_uuid()` | |
| `user_id` | `UUID` | `NOT NULL REFERENCES users(id) ON DELETE CASCADE` | Owner |
| `label` | `VARCHAR(50)` | `DEFAULT 'Home'` | Home, Work, Gift, etc. |
| `recipient_name` | `VARCHAR(150)` | `NOT NULL` | Delivery recipient |
| `phone` | `VARCHAR(20)` | `NOT NULL` | Delivery contact |
| `line_1` | `VARCHAR(255)` | `NOT NULL` | Street address |
| `line_2` | `VARCHAR(255)` | | Apartment/landmark |
| `city` | `VARCHAR(100)` | `NOT NULL` | |
| `state` | `VARCHAR(100)` | `NOT NULL` | |
| `postal_code` | `VARCHAR(20)` | `NOT NULL` | |
| `country` | `VARCHAR(100)` | `NOT NULL DEFAULT 'India'` | |
| `is_default` | `BOOLEAN` | `NOT NULL DEFAULT FALSE` | Enforced unique per user via partial index |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL DEFAULT NOW()` | |

---

### B. Catalog, Age Bands & Variants

#### `categories` (Self-referencing hierarchy)
| Column | Type | Constraints | Notes |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PRIMARY KEY DEFAULT gen_random_uuid()` | |
| `parent_id` | `UUID` | `REFERENCES categories(id) ON DELETE SET NULL` | Supports nested subcategories |
| `name` | `VARCHAR(100)` | `NOT NULL UNIQUE` | e.g., STEM & Learning |
| `slug` | `VARCHAR(120)` | `NOT NULL UNIQUE` | URL-safe slug |
| `description` | `TEXT` | | |
| `is_active` | `BOOLEAN` | `NOT NULL DEFAULT TRUE` | |

#### `age_groups`
| Column | Type | Constraints | Notes |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PRIMARY KEY DEFAULT gen_random_uuid()` | |
| `label` | `VARCHAR(30)` | `NOT NULL UNIQUE` | `'0-2'`, `'3-5'`, `'6-8'`, `'9-12+'` |
| `min_age_months` | `SMALLINT` | `NOT NULL CHECK (min_age_months >= 0)` | |
| `max_age_months` | `SMALLINT` | `CHECK (max_age_months IS NULL OR max_age_months >= min_age_months)` | `NULL` for open-ended upper band |

#### `products` (1:N with `categories`)
| Column | Type | Constraints | Notes |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PRIMARY KEY DEFAULT gen_random_uuid()` | |
| `category_id` | `UUID` | `NOT NULL REFERENCES categories(id) ON DELETE RESTRICT` | |
| `title` | `VARCHAR(200)` | `NOT NULL` | |
| `slug` | `VARCHAR(220)` | `NOT NULL UNIQUE` | |
| `description` | `TEXT` | `NOT NULL` | |
| `brand` | `VARCHAR(100)` | | |
| `safety_tags` | `JSONB` | `NOT NULL DEFAULT '[]'::jsonb` | e.g., `["BPA-Free", "Non-Toxic", "Montessori"]` |
| `has_choking_hazard` | `BOOLEAN` | `NOT NULL DEFAULT FALSE` | Drives mandatory warning badge |
| `dimensions` | `JSONB` | | e.g., `{"length_cm": 30, "width_cm": 20, "piece_count": 64}` |
| `is_archived` | `BOOLEAN` | `NOT NULL DEFAULT FALSE` | Soft delete to preserve order history |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL DEFAULT NOW()` | |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL DEFAULT NOW()` | |

#### `product_age_groups` (M:N join table)
| Column | Type | Constraints | Notes |
| :--- | :--- | :--- | :--- |
| `product_id` | `UUID` | `NOT NULL REFERENCES products(id) ON DELETE CASCADE` | |
| `age_group_id` | `UUID` | `NOT NULL REFERENCES age_groups(id) ON DELETE CASCADE` | |

- **Composite Primary Key:** `PRIMARY KEY (product_id, age_group_id)`

#### `product_variants` (1:N with `products`)
| Column | Type | Constraints | Notes |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PRIMARY KEY DEFAULT gen_random_uuid()` | |
| `product_id` | `UUID` | `NOT NULL REFERENCES products(id) ON DELETE CASCADE` | |
| `sku` | `VARCHAR(64)` | `NOT NULL UNIQUE` | Stock keeping unit |
| `variant_name` | `VARCHAR(100)` | `NOT NULL DEFAULT 'Standard'` | e.g., `'64 Pieces'`, `'Pastel Edition'` |
| `price` | `NUMERIC(10, 2)` | `NOT NULL CHECK (price >= 0)` | Current selling price |
| `compare_at_price` | `NUMERIC(10, 2)` | `CHECK (compare_at_price IS NULL OR compare_at_price >= price)` | Original/MRP price for discounts |
| `stock_quantity` | `INTEGER` | `NOT NULL DEFAULT 0 CHECK (stock_quantity >= 0)` | Prevents negative inventory |
| `is_active` | `BOOLEAN` | `NOT NULL DEFAULT TRUE` | Soft delete/hide variant |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL DEFAULT NOW()` | |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL DEFAULT NOW()` | |

#### `product_images` (1:N with `products`)
| Column | Type | Constraints | Notes |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PRIMARY KEY DEFAULT gen_random_uuid()` | |
| `product_id` | `UUID` | `NOT NULL REFERENCES products(id) ON DELETE CASCADE` | |
| `image_url` | `TEXT` | `NOT NULL` | |
| `alt_text` | `VARCHAR(200)` | | Accessibility text |
| `sort_order` | `SMALLINT` | `NOT NULL DEFAULT 0` | Gallery order |
| `is_primary` | `BOOLEAN` | `NOT NULL DEFAULT FALSE` | Card thumbnail flag |

---

### C. Shopping Cart

#### `carts` (1:1 optional with `users`)
| Column | Type | Constraints | Notes |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PRIMARY KEY DEFAULT gen_random_uuid()` | |
| `user_id` | `UUID` | `UNIQUE REFERENCES users(id) ON DELETE CASCADE` | Logged-in owner |
| `session_key` | `VARCHAR(128)` | `UNIQUE` | Guest cart identifier |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL DEFAULT NOW()` | |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL DEFAULT NOW()` | |

- **Table Constraint:** `CHECK (user_id IS NOT NULL OR session_key IS NOT NULL)`

#### `cart_items` (1:N with `carts`)
| Column | Type | Constraints | Notes |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PRIMARY KEY DEFAULT gen_random_uuid()` | |
| `cart_id` | `UUID` | `NOT NULL REFERENCES carts(id) ON DELETE CASCADE` | |
| `variant_id` | `UUID` | `NOT NULL REFERENCES product_variants(id) ON DELETE CASCADE` | |
| `quantity` | `INTEGER` | `NOT NULL CHECK (quantity > 0)` | |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL DEFAULT NOW()` | |

- **Table Constraint:** `UNIQUE (cart_id, variant_id)`

---

### D. Orders & Payments

#### `orders` (1:N with `users`)
| Column | Type | Constraints | Notes |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PRIMARY KEY DEFAULT gen_random_uuid()` | |
| `order_number` | `VARCHAR(30)` | `NOT NULL UNIQUE` | e.g., `'WB-2026-000142'` |
| `user_id` | `UUID` | `NOT NULL REFERENCES users(id) ON DELETE RESTRICT` | |
| `shipping_address_id` | `UUID` | `REFERENCES addresses(id) ON DELETE SET NULL` | |
| `shipping_address_snapshot` | `JSONB` | `NOT NULL` | Frozen recipient/address copy |
| `status` | `VARCHAR(25)` | `NOT NULL DEFAULT 'pending' CHECK (status IN ('pending', 'paid', 'processing', 'shipped', 'delivered', 'cancelled', 'refunded'))` | Fulfillment state |
| `subtotal` | `NUMERIC(10, 2)` | `NOT NULL CHECK (subtotal >= 0)` | |
| `gift_wrap_enabled` | `BOOLEAN` | `NOT NULL DEFAULT FALSE` | |
| `gift_wrap_fee` | `NUMERIC(10, 2)` | `NOT NULL DEFAULT 0 CHECK (gift_wrap_fee >= 0)` | |
| `gift_message` | `VARCHAR(300)` | | Optional card message |
| `shipping_fee` | `NUMERIC(10, 2)` | `NOT NULL DEFAULT 0 CHECK (shipping_fee >= 0)` | |
| `tax_amount` | `NUMERIC(10, 2)` | `NOT NULL DEFAULT 0 CHECK (tax_amount >= 0)` | |
| `total_amount` | `NUMERIC(10, 2)` | `NOT NULL CHECK (total_amount >= 0)` | |
| `idempotency_key` | `VARCHAR(100)` | `UNIQUE` | Prevents duplicate orders |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL DEFAULT NOW()` | |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL DEFAULT NOW()` | |

#### `order_items` (1:N with `orders`)
| Column | Type | Constraints | Notes |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PRIMARY KEY DEFAULT gen_random_uuid()` | |
| `order_id` | `UUID` | `NOT NULL REFERENCES orders(id) ON DELETE CASCADE` | |
| `variant_id` | `UUID` | `REFERENCES product_variants(id) ON DELETE SET NULL` | Nullable if variant removed later |
| `product_title_snapshot` | `VARCHAR(200)` | `NOT NULL` | Frozen product title |
| `variant_name_snapshot` | `VARCHAR(100)` | `NOT NULL` | Frozen variant label |
| `sku_snapshot` | `VARCHAR(64)` | `NOT NULL` | Frozen SKU |
| `unit_price_snapshot` | `NUMERIC(10, 2)` | `NOT NULL CHECK (unit_price_snapshot >= 0)` | Frozen unit price |
| `tax_amount_snapshot` | `NUMERIC(10, 2)` | `NOT NULL DEFAULT 0` | Frozen tax |
| `quantity` | `INTEGER` | `NOT NULL CHECK (quantity > 0)` | |
| `line_total` | `NUMERIC(10, 2)` | `NOT NULL CHECK (line_total >= 0)` | |

#### `payments` (1:N with `orders`)
| Column | Type | Constraints | Notes |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PRIMARY KEY DEFAULT gen_random_uuid()` | |
| `order_id` | `UUID` | `NOT NULL REFERENCES orders(id) ON DELETE RESTRICT` | Supports multiple attempts/retries |
| `provider` | `VARCHAR(30)` | `NOT NULL` | e.g., `'razorpay'`, `'stripe'` |
| `provider_order_id` | `VARCHAR(128)` | | Gateway order reference |
| `provider_payment_id` | `VARCHAR(128)` | `UNIQUE` | Gateway payment reference |
| `amount` | `NUMERIC(10, 2)` | `NOT NULL CHECK (amount >= 0)` | |
| `currency` | `CHAR(3)` | `NOT NULL DEFAULT 'INR'` | |
| `status` | `VARCHAR(20)` | `NOT NULL DEFAULT 'created' CHECK (status IN ('created', 'authorized', 'captured', 'failed', 'refunded'))` | |
| `raw_webhook_payload` | `JSONB` | | Audit log for webhook payloads |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL DEFAULT NOW()` | |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL DEFAULT NOW()` | |

---

### E. Verified Reviews

#### `reviews` (1:N with `products` and `users`)
| Column | Type | Constraints | Notes |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PRIMARY KEY DEFAULT gen_random_uuid()` | |
| `product_id` | `UUID` | `NOT NULL REFERENCES products(id) ON DELETE CASCADE` | |
| `user_id` | `UUID` | `NOT NULL REFERENCES users(id) ON DELETE CASCADE` | |
| `order_id` | `UUID` | `NOT NULL REFERENCES orders(id) ON DELETE RESTRICT` | Verifies purchase |
| `rating` | `SMALLINT` | `NOT NULL CHECK (rating BETWEEN 1 AND 5)` | 1 to 5 stars |
| `comment` | `TEXT` | | |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL DEFAULT NOW()` | |

- **Table Constraint:** `UNIQUE (user_id, product_id)` (1 review per customer per toy)

---

## 3. Essential Indexes

```sql
-- Fast catalog browsing (category + non-archived toys)
CREATE INDEX idx_products_category_active
    ON products(category_id)
    WHERE is_archived = FALSE;

-- Fast age-band filtering
CREATE INDEX idx_product_age_groups_age
    ON product_age_groups(age_group_id, product_id);

-- Fast safety tag filtering (e.g., "BPA-Free", "Montessori")
CREATE INDEX idx_products_safety_tags_gin
    ON products USING GIN (safety_tags);

-- Fast price range & in-stock filtering
CREATE INDEX idx_variants_price_stock
    ON product_variants(product_id, price)
    WHERE is_active = TRUE AND stock_quantity > 0;

-- Fast customer order history & admin status dashboard
CREATE INDEX idx_orders_user_created
    ON orders(user_id, created_at DESC);

CREATE INDEX idx_orders_status
    ON orders(status, created_at DESC);

-- Guarantee only one default address per user
CREATE UNIQUE INDEX idx_addresses_single_default
    ON addresses(user_id)
    WHERE is_default = TRUE;
```

---

## 4. Historical Integrity & Concurrency Rules

1. **Snapshot everything financial at checkout:**
   `order_items` copies `product_title_snapshot`, `variant_name_snapshot`, `sku_snapshot`, `unit_price_snapshot`, and `tax_amount_snapshot`, while `orders` copies `shipping_address_snapshot`. Editing a toy price or deleting a user address later will never alter historical receipts.
2. **Never hard-delete ordered products:**
   Use `is_archived = TRUE` on `products` and `is_active = FALSE` on `product_variants`, paired with `ON DELETE SET NULL` on `order_items.variant_id` so foreign keys remain intact.
3. **Prevent overselling during checkout:**
   Wrap order creation in a database transaction and lock the variant row before deducting stock:
   ```sql
   SELECT stock_quantity
   FROM product_variants
   WHERE id = $1
   FOR UPDATE;
   ```
   The `CHECK (stock_quantity >= 0)` constraint acts as the final safety net.
