# 📖 SmartStockBot - Interactive User Guide (Week 10)

Welcome to the official User Guide for **SmartStockBot**. This deployment documentation maps out the non-textual interaction mechanics engineered for both Store Owners and Staff Members. 

By upgrading our presentation models from legacy text command strings to reactive hardware button matrices (Reply/Inline Keyboards), we have achieved a zero-typography error rate.

---

## 🛠️ 1. Complete System Interface Layout Maps (Textual Button Trees)

Below are the operational structural matrices mapped directly to the active system message handlers (`bot/handlers/`) and dynamic keyboard modules:

### 👑 A. Owner Control Matrix (ផ្ទាំងគ្រប់គ្រងសម្រាប់ម្ចាស់ហាង)
When authorized as an **Owner**, the bot replaces the default system keyboard with a unified multi-column command grid split across pagination nodes:

* **Menu Page 1 Layout:**
    ```text
    ┌───────────────────────────────┬───────────────────────────────┐
    │ 🔍 ស្វែងរក / ពិនិត្យស្តុក        │ 📷 ស្កេនបាកូដ                  │
    ├───────────────────────────────┼───────────────────────────────┤
    │ 🛒 បង់ប្រាក់រហ័ស               │ ⚠️ រាយការណ៍ទំនិញខូច            │
    ├───────────────────────────────┼───────────────────────────────┤
    │ 📊 របាយការណ៍ប្រចាំថ្ងៃ         │ 📅 របាយការណ៍ប្រចាំខែ        │
    ├───────────────────────────────┼───────────────────────────────┤
    │ 📥 ទាញយកជា Excel              │ ⚙️ កែប្រែស្តុកច្រើនដង          │
    └───────────────────────────────┴───────────────────────────────┘
    ```
* **Menu Page 2 Layout (Pagination):**
    ```text
    ┌───────────────────────────────┬───────────────────────────────┐
    │ 📥 ទាញយកជា Excel              │ ⚙️ កែប្រែស្តុកច្រើនដង          │
    ├───────────────────────────────┼───────────────────────────────┤
    │ ➕ បន្ថែមទំនិញថ្មី               │ 🏢 ការកំណត់សាខា               │
    ├───────────────────────────────┼───────────────────────────────┤
    │ 📋 មើលបញ្ជីទំនិញទាំងអស់        │ 📜 ប្រវត្តិនៃការកែប្រែស្តុក     │
    ├───────────────────────────────┴───────────────────────────────┤
    │                        🗑️ លុបទំនិញចោល                         │
    └───────────────────────────────────────────────────────────────┘
    `````

### 🧑‍💼 B. Staff Operational Matrix (ផ្ទាំងសម្រាប់បុគ្គលិក)
When authorized under the **Staff** security state context, the bot structural layout restricts administrative loops, displaying only fast execution point-of-sale commands:

```text
┌───────────────────────────────┬───────────────────────────────┐
│ 🔍 ស្វែងរក / ពិនិត្យស្តុក        │ 📷 ស្កេនបាកូដ                  │
├───────────────────────────────┼───────────────────────────────┤
│ 🛒 បង់ប្រាក់រហ័ស               │ ⚠️ រាយការណ៍ទំនិញខូច            │
└───────────────────────────────┴───────────────────────────────┘

 `````

## 🔄 2. Dynamic Transaction Lifecycle (No-Typing Workflow)
The structural flow diagram below outlines the system processing lifecycle when executing item checks, cart accumulation, and point-of-sale (POS) settlement entirely via UI buttons:

```mermaid

graph TD
    User([🧑 User Session]) -->|1. Presses '🔍 ស្វែងរក / ពិនិត្យស្តុក'| ReplyKB[Reply Keyboard Event]
    ReplyKB -->|2. Triggers Multi-Row Query| Handler[staff_handlers.py / owner_handlers.py]
    
    subgraph UI Generation Context
        Handler -->|3. Query Stock States| Database[(Supabase DB)]
        Database -->|4. Return Live Arrays| GridBuilder[bot/ui/keyboards.py]
        GridBuilder -->|5. Render Native Grid| InlineKB{Dynamic Inline Catalog}
    end
    
    InlineKB -->|6. Click Inline Button 'add_to_cart:prod_id'| CallbackRouter[Callback Query Parser]
    
    subgraph Atomic Validation & Security
        CallbackRouter -->|7. Instantly Fire answerCallbackQuery| ClearSpinner[Clear Telegram Spinner]
        CallbackRouter -->|8. Mutex Status Check| RaceCondition{Is Order Processed?}
        RaceCondition -->|Yes - Abort Exploit| Alert[Show Alert: Already Completed!]
        RaceCondition -->|No - Safe Loop| DB_Commit[Execute Database State Update]
    end
    
    DB_Commit -->|9. Refresh UI via editMessageText| TargetReply([🎉 Receipt Compiled Successfully!]

 ````

## 🛡️ 3. Architectural Verification Checklist (For Academic Audit)
Elimination of Typed Arguments: Users are completely restricted from passing open string parameters for catalog lookups. All selection loops are safely executed via compact inline tokenized objects (action_name:target_id).

Double-Click Exploits Defeated: Background data streams perform resource-state lookups before computing state modifications. Secondary query updates matching a historical signature block drop out safely, protecting ledger accounting records.

Graceful Spinner Compliance: Every active callback query subscription invokes an instant context response acknowledgment, resolving UI loading latency indicators on consumer endpoint interfaces.