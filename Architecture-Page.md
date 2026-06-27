# ស្ថាបត្យកម្មប្រព័ន្ធ និងរចនាសម្ព័ន្ធទិន្នន័យ (System Architecture & Database Design)

ទំព័រនេះបង្ហាញពី Physical Entity-Relationship Diagram (ERD) និងយុទ្ធសាស្ត្របង្កើតមូលដ្ឋានទិន្នន័យសម្រាប់ Delivery Bot។

## ១. Physical Entity-Relationship Diagram (ERD)
គំនូសតាងនេះបង្ហាញពីទំនាក់ទំនងរវាងតារាង `users`, `products`, និង `orders` រួមទាំង Data Types និង Key Constraints ទាំងអស់។



## ២. Database Schema (DDL Verification)
មូលដ្ឋានទិន្នន័យរបស់យើងត្រូវបានបង្កើតឡើងតាមរយៈ script ឈ្មោះ `schema.sql` ដែលស្ថិតនៅក្នុង `src/models/`។ នេះធានាថាការបង្កើត Database មានភាពត្រឹមត្រូវ និងអាចធ្វើស្វ័យប្រវត្តិកម្មបាន (មិនមែន GUI)។

**កូដសម្រាប់បង្កើតតារាង (src/models/schema.sql):**
```sql
-- src/models/schema.sql
-- រចនាសម្ព័ន្ធ Database សម្រាប់ Delivery Telegram Bot
CREATE TABLE IF NOT EXISTS users (
    user_id BIGINT PRIMARY KEY,
    username VARCHAR(255),
    first_name VARCHAR(255),
    phone VARCHAR(32),
    registered_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS orders (
    order_id SERIAL PRIMARY KEY,
    user_id BIGINT REFERENCES users(user_id),
    item_name VARCHAR(255) NOT NULL,
    status VARCHAR(64) DEFAULT 'កំពុងរៀបចំ',
    order_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS dispatches (
    dispatch_id SERIAL PRIMARY KEY,
    driver_id BIGINT,
    customer_phone VARCHAR(32),
    customer_id BIGINT,
    item_details TEXT,
    customer_location VARCHAR(255),
    status VARCHAR(64) DEFAULT 'កំពុងដឹកជញ្ជូន',
    dispatch_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);


### ២. ការអនុវត្តជាក់ស្តែងក្នុង Repository (សម្រាប់បង្ហាញគ្រូ)

#### ក. ការបង្កើតឯកសារ `schema.sql`
សូមបង្កើត Folder មួយឈ្មោះ `models` ក្នុង `src` ហើយដាក់ឯកសារ `schema.sql` ជាមួយនឹងកូដ SQL ដូចខាងលើ។ នេះគឺជាការតម្រូវដ៏សំខាន់សម្រាប់សប្តាហ៍ទី ៨។

#### ខ. ការបង្កើត Command `/view_catalog` (Live Dynamic Read)
ដើម្បីឱ្យគ្រូឃើញថា Bot របស់អ្នកអានទិន្នន័យផ្ទាល់ពី Database សូមសរសេរកូដនៅក្នុង Bot របស់អ្នកដូចនេះ៖

```python
# ឧទាហរណ៍កូដសម្រាប់ទាញទិន្នន័យផលិតផលមកបង្ហាញជា Menu
@bot.command('view_catalog')
def view_catalog(message):
    conn = get_db_connection()
    cursor = conn.cursor()
    cursor.execute("SELECT name, price FROM products")
    products = cursor.fetchall() # ទាញទិន្នន័យ Live ពីតារាង products
    
    # បង្កើតជា Menu
    response = "បញ្ជីទំនិញមានស្រាប់:\n"
    for p in products:
        response += f"- {p[0]}: ${p[1]}\n"
    
    bot.reply_to(message, response)
    cursor.close()
    conn.close()

date 6/27/2026