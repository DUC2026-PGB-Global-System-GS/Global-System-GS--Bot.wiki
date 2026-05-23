# Technical Lab Implementation Step 1: Logic Mapping

This section outlines the system logic, user workflows, and database mapping required to implement our automated dispatching Telegram Bot.

---

## 🗺️ System Workflow Logic

The automation workflow bridges the communication gap between Micro-Vendors and Delivery Drivers using **Supabase** as the central database broker.

### 1. Micro-Vendor Workflow (Order Creation)
* **Trigger:** Vendor initiates the bot using the `/create_order` command or by tapping the "Create Order" custom button.
* **Stateful Input:** The bot guides the vendor through a stateful wizard to collect:
  1. Customer Contact Details
  2. Delivery/Drop-off Location
  3. Pricing (Item cost + Delivery fee)
* **Data Persistence:** The bot inserts a new record into the database with a default status of `pending`.
* **Broadcast Mechanism:** The bot pushes a structured notification card containing the job details to the **Drivers Group/Channel**.

### 2. Delivery Driver Workflow (Order Acceptance)
* **Notification:** Drivers monitor incoming broadcasted cards featuring an **"Accept Job"** inline button.
* **Concurrency Check (Race Condition Prevention):** When a driver clicks "Accept":
  * The system performs an atomic query to check if the status is still `pending`.
  * **Success:** The state transitions to `accepted` and assigns the `driver_id`.
  * **Failure:** If already claimed, an alert message is triggered: *"This job has already been taken."*
* **Confirmation Handshake:**
  * **To Driver:** The bot private messages (DM) full customer contacts and route details.
  * **To Vendor:** The bot alerts the vendor that Driver X has accepted the order.

---

## 🗄️ Database Schema Design (Supabase)

To support the state-driven logic above, the backend utilizes three primary tables: