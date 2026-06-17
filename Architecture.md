# 🏛️ Week 8: Technical Architecture & Database Design

This page documents the official database architecture and technical system mapping for **SmartStockBot**. The database is hosted on **Supabase (PostgreSQL)**, enforcing strict data integrity, operational safety, and atomic business workflows across multi-branch environments.

---

📊 1. Physical Entity-Relationship Diagram (ERD)

The diagram below details the physical database structure, explicitly outlining data types, constraints, Primary Keys (PK), Foreign Keys (FK), and strict relational cardinalities.

```mermaid
erDiagram
    BRANCHES {
        UUID id PK
        VARCHAR name
        TEXT location
        TIMESTAMPTZ created_at
    }

    USERS {
        BIGINT telegram_id PK
        user_role role
        UUID branch_id FK
        VARCHAR full_name
        TIMESTAMPTZ created_at
    }

    ITEMS {
        UUID id PK
        VARCHAR barcode UK
        VARCHAR name
        DECIMAL price
        INTEGER low_stock_threshold
        BOOLEAN is_active
        TIMESTAMPTZ created_at
    }

    INVENTORY {
        UUID item_id PK_FK
        UUID branch_id PK_FK
        INTEGER quantity
        TIMESTAMPTZ updated_at
    }

    TRANSACTIONS {
        UUID id PK
        UUID item_id FK
        UUID branch_id FK
        BIGINT user_id FK
        transaction_type type
        INTEGER quantity
        transaction_status status
        TIMESTAMPTZ created_at
    }

    DEFECT_LOGS {
        UUID id PK
        UUID item_id FK
        UUID branch_id FK
        BIGINT user_id FK
        INTEGER quantity
        TEXT photo_file_id
        TIMESTAMPTZ created_at
    }

    BRANCHES ||--o{ USERS : "employs"
    ITEMS ||--o{ INVENTORY : "stocked_in"
    BRANCHES ||--o{ INVENTORY : "maintains"
    ITEMS ||--o{ TRANSACTIONS : "logs"
    BRANCHES ||--o{ TRANSACTIONS : "tracks"
    USERS ||--o{ TRANSACTIONS : "executes"
    ITEMS ||--o{ DEFECT_LOGS : "records"
    BRANCHES ||--o{ DEFECT_LOGS : "isolates"
    USERS ||--o{ DEFECT_LOGS : "reports"

# 🏛️ Week 9: Technical Architecture & Service Layer Refactoring

This page documents the technical architectural refactoring of **SmartStockBot** for Week 9, focusing on migrating from a coupled interaction router into an enterprise-standard **Separation of Concerns (SoC)** model. Core computations, mathematical aggregations, and file serialization routines have been decoupled from message routing mechanisms to enforce system stability and maintainable execution paths.

---

📂 1. Repository Structural Alignment

To prevent the accumulation of heavy business rules within transaction event controllers, our codebase has been cleanly partitioned into specific execution contexts. Below is the updated physical architecture mapping directly to our code repository layouts:
SmartStockBot/
│
├── bot/                       # កូដស្នូលរបស់ Telegram Bot
│   ├── handlers/              # គ្រប់គ្រងការបញ្ជា (Owner, Staff, Common)
│   ├── database/              # មុខងារទាក់ទងនឹង Database (Supabase)
│   ├── middlewares/           # គ្រប់គ្រងសិទ្ធិអ្នកប្រើប្រាស់
│   └── ui/                    # រៀបចំ Keyboards នៅក្នុង Bot
│
├── webapp/                    # កូដ Telegram Mini App (React)
│   ├── src/
│   │   ├── App.jsx            # ផ្ទាំងផ្លាស់ប្តូរ (Router)
│   │   ├── Dashboard.jsx      # ផ្ទាំង Owner
│   │   ├── POS.jsx            # ផ្ទាំង Staff
│   │   └── index.css          # រចនាបទ UI
│
├── run_polling.py             # ឯកសារសម្រាប់ចាប់ផ្តើមដំណើរការ Bot
├── schema.sql                 # ទម្រង់ Database Tables
└── README.md                  # ឯកសារជំនួយនេះ
🔄 2. Interaction Lifecycle & Logic Processing Flow

The flowchart below displays how transaction records are captured, parsed, and calculated within the unified state execution architecture inside `owner_handlers.py`:

```mermaid
graph TD
    User([🧑 Owner / Store Management]) -->|1. Presses '📊 របាយការណ៍ប្រចាំថ្ងៃ'| Router[bot/handlers/owner_handlers.py]
    
    subgraph Unified Execution Block (owner_handlers.py)
        Router -->|2. Check FSM State| FSM{Waiting For Date?}
        FSM -->|Valid State Context| DB_Call[3. Fetch Query directly via supabase_client]
        DB_Call -->|4. Return JSON Rows| Data_Loop[5. Local Matrix Calculation Loops]
        Note over Data_Loop: Computes Total Income, Sold Item Quantity,<br/>and logs Damage/Delete variations
        Data_Loop -->|6. Compile Text UI String| UI_Format[Dynamic Markdown Compiler]
    end
    
    DB_Call <-->|Network Request| Supabase[(Supabase Database)]
    UI_Format -->|7. Reply Message Interface| User