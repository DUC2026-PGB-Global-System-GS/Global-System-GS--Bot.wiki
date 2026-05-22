# 📂 Database Schema & Bot Workflow (Phase 2)

This document maps out the system architecture, relational database tables, and structural chat workflows required for the Delivery Assistant Telegram Bot.

---

## 🗄️ 1. Database Schema (PostgreSQL)

We utilize a relational database structure to handle persistent data and ensure full transparency of delivery tracking logs.

### 1.1 Users Table (`users`)
Stores registration information, phone numbers, and permission roles for both administrators and delivery personnel.
```sql
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    telegram_id BIGINT UNIQUE NOT NULL,
    username VARCHAR(100),
    full_name VARCHAR(150) NOT NULL,
    phone_number VARCHAR(20),
    role VARCHAR(20) NOT NULL CHECK (role IN ('admin', 'driver')),
    status VARCHAR(20) DEFAULT 'pending' CHECK (status IN ('pending', 'approved', 'blocked')),
    created_at TIMESTAMP DEFAULT NOW()
);
CREATE TABLE orders (
    id SERIAL PRIMARY KEY,
    admin_id BIGINT REFERENCES users(telegram_id),
    driver_id BIGINT REFERENCES users(telegram_id),
    customer_name VARCHAR(150) NOT NULL,
    customer_phone VARCHAR(20) NOT NULL,
    delivery_address TEXT NOT NULL,
    delivery_fee NUMERIC(6,2) NOT NULL,
    status VARCHAR(25) DEFAULT 'pending' CHECK (status IN ('pending', 'picked_up', 'delivered', 'cancelled')),
    created_at TIMESTAMP DEFAULT NOW()
);
CREATE TABLE status_logs (
    id SERIAL PRIMARY KEY,
    order_id INT REFERENCES orders(id) ON DELETE CASCADE,
    changed_by BIGINT REFERENCES users(telegram_id),
    old_status VARCHAR(25) NOT NULL,
    new_status VARCHAR(25) NOT NULL,
    changed_at TIMESTAMP DEFAULT NOW()
);