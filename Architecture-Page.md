# ស្ថាបត្យកម្មប្រព័ន្ធ និងរចនាសម្ព័ន្ធទិន្នន័យ (System Architecture & Database Design)

ទំព័រនេះបង្ហាញពី Physical Entity-Relationship Diagram (ERD) និងយុទ្ធសាស្ត្របង្កើតមូលដ្ឋានទិន្នន័យសម្រាប់ Delivery Bot។

## ១. Physical Entity-Relationship Diagram (ERD)
គំនូសតាងនេះបង្ហាញពីទំនាក់ទំនងរវាងតារាង `users`, `products`, និង `orders` រួមទាំង Data Types និង Key Constraints ទាំងអស់។



## ២. Database Schema (DDL Verification)
មូលដ្ឋានទិន្នន័យរបស់យើងត្រូវបានបង្កើតឡើងតាមរយៈ script ឈ្មោះ `schema.sql` ដែលស្ថិតនៅក្នុង `src/models/`។ នេះធានាថាការបង្កើត Database មានភាពត្រឹមត្រូវ និងអាចធ្វើស្វ័យប្រវត្តិកម្មបាន (មិនមែន GUI)។

**កូដសម្រាប់បង្កើតតារាង (src/models/schema.sql):**

```mermaid
erDiagram
    users ||--o{ orders : "places"

    users {
        bigint user_id PK
        varchar username
        varchar first_name
        varchar phone
        timestamp registered_date
    }

    orders {
        serial order_id PK
        bigint user_id FK
        varchar item_name
        varchar status
        timestamp order_date
    }

    dispatches {
        serial dispatch_id PK
        bigint driver_id
        varchar customer_phone
        bigint customer_id
        text item_details
        varchar customer_location
        varchar status
        timestamp dispatch_date
    }
date 6/27/2026
