# 📜 Project Charter

## 1. Project Overview
* **Project Name:** Delivery Assistant Telegram Bot
* **Course:** Software Project Development (SPD)
* **Academic Year:** 2026
* **Target Audience / Client:** Delivery Drivers, Shop Admins, and Micro-Vendors

---

## 2. Project Problem Statement & Justification
### 🔴 Problem Statement
Currently, managing deliveries manually through traditional chat groups or phone calls causes significant delays, frequent miscommunications regarding drop-off locations, and difficulties in tracking package status. Shop admins and delivery drivers waste time manually confirming addresses and order statuses, leading to inefficiencies and reduced customer satisfaction.

### 💡 Proposed Solution
To develop an automated **Delivery Assistant Telegram Bot** that streamlines order dispatching, real-time status updates (e.g., Pending, Picked Up, Delivered), and delivery task management directly within Telegram, reducing manual administrative workload and accelerating delivery response times.

---

## 3. Project Objectives
* 🎯 To design and deploy a functional Delivery Assistant Telegram Bot solution by the end of the semester.
* 🎯 To integrate the bot with a secure database for tracking orders, drivers, and delivery history.
* 🎯 To provide a mobile-responsive dashboard or view for tracking active deliveries and managing status updates.
* 🎯 To achieve 95% accuracy in automated order distribution and status notifications during testing.

---

## 4. Scope of Work

### 📦 In-Scope (អ្វីដែលប្រព័ន្ធនឹងធ្វើ)
* **Automated Welcome & Menu:** Interactive main menu using inline keyboard buttons for drivers and admins.
* **Driver Registration:** Simple user onboarding and driver profile verification.
* **Order Management:** Ability for admins to create delivery tasks and for drivers to accept/update them.
* **Status Tracking:** Real-time updates on delivery progress (e.g., Pending ➡️ In Progress ➡️ Delivered).
* **Database Storage:** Reliable storage for user data, transaction logs, and order status histories.

### ❌ Out-of-Scope (អ្វីដែលប្រព័ន្ធមិនធ្វើ)
* **Live GPS Map Tracking:** The bot will not track drivers live on a continuous map (it will use text-based location/address details).
* **Dedicated Native Apps:** No separate iOS/Android apps; the system operates entirely within Telegram and a responsive web environment.
* **Automated Bank Payouts:** No automated payroll integration; delivery fees and financial records will be handled manually via standard payment screenshots.

---

## 5. High-Level Project Timeline & Milestones

| Milestone / Phase | Key Deliverables | Target Deadline | Status |
| :--- | :--- | :--- | :--- |
| **Phase 1: Initiation** | Project Charter & Stakeholder Analysis | May 2026 | ✅ Completed |
| **Phase 2: Design & Planning** | Database Schema, Wireframes & Bot Flow Diagram | June 2026 | ⏳ In Progress |
| **Phase 3: Development** | Bot Logic, Delivery Workflows & Database Integration | June 2026 | 📅 Planned |
| **Phase 4: Testing & QA** | Bug Fixing & User Acceptance Testing (UAT) with Drivers | July 2026 | 📅 Planned |
| **Phase 5: Deployment** | Live Bot Launch & Wiki Documentation Handover | July 2026 | 📅 Planned |

---

## 6. Project Risks & Mitigation Strategies

* **Risk 1: Telegram API Limitations or Updates**
  * *Mitigation:* Constantly monitor Telegram Bot API updates and utilize stable, widely-supported developer libraries (e.g., Telegraf or python-telegram-bot).
* **Risk 2: Scope Creep (ទំហំការងាររីកធំធាត់ហួសផែនការ)**
  * *Mitigation:* Strictly adhere to the core core features of delivery tracking listed in this charter and defer advanced features (like automated route optimization) to future updates.
* **Risk 3: Server/Hosting Downtime**
  * *Mitigation:* Utilize reliable hosting platforms (such as Render, Supabase, or Firebase) with error-logging mechanisms to ensure high availability for drivers on the road.