# ស្ថាបត្យកម្មប្រព័ន្ធ និងរចនាសម្ព័ន្ធទិន្នន័យ (System Architecture & Database Design)

ទំព័រនេះបង្ហាញពី Physical Entity-Relationship Diagram (ERD) និងយុទ្ធសាស្ត្របង្កើតមូលដ្ឋានទិន្នន័យសម្រាប់ Delivery Bot។

## ១. Physical Entity-Relationship Diagram (ERD)
គំនូសតាងនេះបង្ហាញពីទំនាក់ទំនងរវាងតារាង `users`, `products`, និង `orders` រួមទាំង Data Types និង Key Constraints ទាំងអស់។



## ២. Database Schema (DDL Verification)
មូលដ្ឋានទិន្នន័យរបស់យើងត្រូវបានបង្កើតឡើងតាមរយៈ script ឈ្មោះ `schema.sql` ដែលស្ថិតនៅក្នុង `src/models/`។ នេះធានាថាការបង្កើត Database មានភាពត្រឹមត្រូវ និងអាចធ្វើស្វ័យប្រវត្តិកម្មបាន (មិនមែន GUI)។

**កូដសម្រាប់បង្កើតតារាង (src/models/schema.sql):**

```meraid
erDaigram

// កូដសម្រាប់បង្កើត ERD
Table users {
  user_id bigint [primary key]
  username varchar
  first_name varchar
  phone varchar
  registered_date timestamp
}

Table orders {
  order_id serial [primary key]
  user_id bigint
  item_name varchar
  status varchar
  order_date timestamp
}

Table dispatches {
  dispatch_id serial [primary key]
  driver_id bigint
  customer_phone varchar
  customer_id bigint
  item_details text
  customer_location varchar
  status varchar
  dispatch_date timestamp
}

Ref: users.user_id < orders.user_id 
// ទំនាក់ទំនង One-to-Many
```
date 6/27/2026
