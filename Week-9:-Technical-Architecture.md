---

## 🔄 2. Interaction Lifecycle & Logic Processing Flow

The flowchart below displays how transaction records are captured, parsed, and calculated within the unified state execution architecture inside `owner_handlers.py`:

```mermaid
graph TD
    User([🧑 Owner / Store Management]) -->|1. Presses 📊 របាយការណ៍ប្រចាំថ្ងៃ| Router[bot/handlers/owner_handlers.py]
    
    subgraph Unified Execution Block
        Router -->|2. Check FSM State| FSM{Waiting For Date?}
        FSM -->|Valid State Context| DB_Call[3. Fetch Query via supabase_client]
        DB_Call -->|4. Return JSON Rows| Data_Loop[5. Local Matrix Calculation Loops]
        Data_Loop -->|6. Compile Text UI String| UI_Format[Dynamic Markdown Compiler]
    end
    
    DB_Call <-->|Network Request| Supabase[(Supabase Database)]
    UI_Format -->|7. Reply Message Interface| User