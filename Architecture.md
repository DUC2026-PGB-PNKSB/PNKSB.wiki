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