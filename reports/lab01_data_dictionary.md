
# Lab 01: Initial Data Dictionary

| Table | Column | Data Type | Description | Example Value |
| :--- | :--- | :--- | :--- | :--- |
| `customers` | `customer_id` | String | Order-specific customer identifier linked to `orders` | `06b8999e2fba1a1fbc88172c00ba8bc7` |
| `customers` | `customer_unique_id` | String | Unique permanent identifier for an individual customer | `861eff4711a542e4b93843c6dd7febb0` |
| `customers` | `customer_zip_code_prefix` | Integer | First 5 digits of the customer's zip code | `14409` |
| `customers` | `customer_city` | String | Customer's city name | `franca` |
| `customers` | `customer_state` | String | 2-letter Brazilian state code | `SP` |
| `orders` | `order_id` | String | Primary key uniquely identifying each order | `e481f51cbdc54678b7cc49136f2d6af7` |
| `orders` | `customer_id` | String | Foreign key linking to `customers.customer_id` | `9ef432eb6251297304e76186b10a928d` |
| `orders` | `order_status` | String | Current status of the order (`delivered`, `shipped`, `canceled`, etc.) | `delivered` |
| `orders` | `order_purchase_timestamp` | Timestamp | Date and time when the order was placed | `2017-10-02 10:56:33` |
| `orders` | `order_delivered_customer_date` | Timestamp | Actual delivery timestamp when received by customer | `2017-10-10 21:25:13` |
| `orders` | `order_estimated_delivery_date` | Timestamp | Estimated delivery date shown to customer at purchase | `2017-10-18 00:00:00` |
| `order_items` | `order_id` | String | Foreign key linking to `orders.order_id` | `00010242fe8c5a6d1ba2dd792cb16214` |
| `order_items` | `order_item_id` | Integer | Sequential item number within a single order | `1` |
| `order_items` | `product_id` | String | Foreign key linking to `products.product_id` | `4244733e06e7ecb4970a6e2683c13e61` |
| `order_items` | `seller_id` | String | Foreign key linking to `sellers.seller_id` | `48436dade18ac8b2bce089ec2a041202` |
| `order_items` | `price` | Float | Item price in Brazilian Reais (BRL) | `58.90` |
| `order_items` | `freight_value` | Float | Shipping cost for the item in BRL | `13.29` |
