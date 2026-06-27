 # 📱 សៀវភៅណែនាំអ្នកប្រើប្រាស់៖ ចំណុចប្រទាក់កម្រិតខ្ពស់ និងការគ្រប់គ្រងអន្តរកម្ម

**ឈ្មោះប្រព័ន្ធ៖** Global-System Automation Bot  
**វេទិកាគោលដៅ៖** Telegram Client (Desktop / Web / Mobile)  
**គំរូរចនា៖** បទពិសោធន៍ប្រើប្រាស់ដោយមិនបាច់វាយអក្សរ (Zero-Typing User Experience - Week 10 Milestone)

---

## 1. ទស្សនវិជ្ជាអន្តរកម្មនៃប្រព័ន្ធ (System Interaction Philosophy)

ដើម្បីបំបាត់ភាពស្មុគស្មាញក្នុងការប្រើប្រាស់ និងទប់ស្កាត់ការគាំងប្រព័ន្ធ Backend ដែលបណ្តាលមកពីកំហុសវាយអក្សរឬលេខរបស់អ្នកប្រើប្រាស់ ប្រព័ន្ធ **Global-System** បានលុបបំបាត់ចោលទាំងស្រុងនូវការបញ្ជាតាមរយៈអក្សរឆៅ (Text-based arguments)។ 

ពេលនេះ កម្មវិធីដំណើរការទាំងស្រុងលើ **រចនាសម្ព័ន្ធក្តារចុចទ្វេ (Dual-Keyboard UI Hierarchy)** ដែលអនុញ្ញាតឱ្យអ្នកប្រើប្រាស់អនុវត្តដំណើរការទិញទំនិញពេញលេញ (ស្វែងរក -> ជ្រើសរើស -> ពិនិត្យកន្ត្រក -> គិតប្រាក់) តាមរយៈការចុចប៊ូតុងតែមួយមុខគត់។

---

## 2. ស្ថាបត្យកម្មធាតុចំណុចប្រទាក់ (Interface Element Architecture)

### 2.1 ស្រទាប់រុករកអចិន្ត្រៃយ៍ (Persistent Navigation - Reply Keyboards)
Reply Keyboards ជំនួសក្តារចុចធម្មតារបស់ទូរស័ព្ទដោយប៊ូតុងគំរូដែលជាប់នៅផ្នែកខាងក្រោមនៃអេក្រង់ជានិច្ច។ ការចុចប៊ូតុងទាំងនេះបង្ខំឱ្យ Client បញ្ជូនពាក្យបញ្ជាអក្សរដែលបានកំណត់ទុកជាមុនទៅកាន់ `Dispatcher`៖

* `[ 📦 មើលបញ្ជីទំនិញ (Catalog) ]` ──► ដំណើរការ Query ទៅកាន់មូលដ្ឋានទិន្នន័យដើម្បីទាញយក និងបង្ហាញកាតទំនិញក្នុងរង្វិលជុំ (Loop)។
* `[ 🔍 តាមដានបញ្ញញើ ]` ──► ចាប់ផ្តើមដំណើរការស្វែងរកស្ថានភាពកញ្ចប់អីវ៉ាន់។
* `[ 🛒 គិតប្រាក់ (Checkout) ]` ──► បញ្ជាឱ្យសេវាកម្មគណនាវិក្កយបត្រដំណើរការ។

### 2.2 ស្រទាប់សកម្មភាពតាមបរិបទ (Context-Specific Actions - Inline Keyboards)
Inline Keyboards ត្រូវបានភ្ជាប់ដោយផ្ទាល់នៅខាងក្រោមប្រអប់សារនីមួយៗ។ ខុសពី Reply Keyboard ការចុចប៊ូតុង Inline **មិនបង្ហាញអក្សរចូលក្នុងប្រវត្តិ Chat នោះទេ** ប៉ុន្តែវាបញ្ជូនកញ្ចប់ទិន្នន័យទំហំ 64-byte ទៅកាន់ Backend ដោយស្ងាត់ៗ ដែលហៅថា `Callback Query`។

* **ពិធីការទិន្នន័យបង្រួញ (Compact String Protocol)៖** ដោយសារ Telegram កំណត់ទំហំអតិបរមាត្រឹម 64 bytes ទិន្នន័យត្រូវបានចងក្រងតាមទម្រង់៖ `action_name:target_id`
* **ឧទាហរណ៍៖** ការចុចប៊ូតុង `[ ➕ ទិញភ្លាម ($18.50) ]` នឹងបញ្ជូនទិន្នន័យស្រាល `buy:prod_1` ទៅកាន់ `handlers/commands.py`។

---

## 3. វដ្តជីវិត Callback និងសុវត្ថិភាពទប់ស្កាត់ការគាំង

ពេលសកម្មភាព Inline ត្រូវបានបញ្ជា Backend នឹងដំណើរការផ្លាស់ប្តូរទិន្នន័យ ខណៈពេលដែលបញ្ជាបិទ Loading Spinner នៅលើ UI ភ្លាមៗមិនឱ្យគាំង។

### យន្តការទប់ស្កាត់ការចុចប៊ូតុង ២ ដងលឿនៗ (Double-Click Race Condition Trap)
ដើម្បីបំពេញលក្ខខណ្ឌ **Deliverable 3 & Task B** កូដ Handler បានអនុវត្តប្រព័ន្ធចាក់សោរអង្គចងចាំ (In-memory resource locking) មុននឹងបញ្ជូនទិន្នន័យចូល Database៖

```mermaid
stateDiagram-v2
    [*] --> InlineClick: អ្នកប្រើប្រាស់ចុច [➕ ដាក់ចូលកន្ត្រក]
    
    state InlineClick {
        Payload: បញ្ជូនទិន្នន័យ (buy:prod_1)
    }

    InlineClick --> SecurityCheck: Parser បំបែកខ្សែអក្សរ
    
    state SecurityCheck {
        Memory: ត្រួតពិនិត្យតារាង TRANSACTION_LOCKS
    }

    SecurityCheck --> Processed: តម្លៃ Lock == None
    SecurityCheck --> Blocked: តម្លៃ Lock == 'PROCESSED'

    Processed --> UI_Update: ចាក់សោរទិន្នន័យ + កែប្រែអក្សរលើសារ
    Blocked --> AlertModal: បង្ហាញ Modal (show_alert=True)

    UI_Update --> StopSpinner: await answerCallbackQuery()
    AlertModal --> StopSpinner: await answerCallbackQuery()