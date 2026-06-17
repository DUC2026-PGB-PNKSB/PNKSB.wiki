# 🏛️ Week 9: Technical Architecture & Handler Component Design

This page documents the technical architectural refactoring of **SmartStockBot** for Week 9. To optimize response times and simplify state interaction paths, our technical implementation localizes reporting algorithms, batch text tokenizers, and Excel serialization workflows directly within the interactive message handler layer.

---

## 📂 1. Repository Structural Alignment

Our codebase consolidates processing logic directly inside the presentation context (`bot/handlers/`) to maintain an agile framework execution loop. Below is the exact structural architecture matching our live project deployment:
```text
SmartStockBot/
├── bot/                           # កូដស្នូលរបស់ Telegram Bot
│   ├── background_tasks/          # ភារកិច្ចដំណើរការនៅផ្ទៃខាងក្រោយ
│   │   └── low_stock_alert.py     # ពិនិត្យ និងជូនដំណឹងពេលទំនិញជិតអស់ពីស្តុក
│   ├── database/                  # មុខងារទាក់ទងនឹង Database (Data Access Layer)
│   │   └── supabase_client.py     # ភ្ជាប់ និងទាញទិន្នន័យផ្ទាល់ពី Supabase
│   ├── handlers/                  # គ្រប់គ្រងការបញ្ជា និងលំហូរការងារ (Presentation Layer)
│   │   ├── base_handlers.py       # គ្រប់គ្រងការបញ្ជាទូទៅ (General Commands)
│   │   ├── owner_handlers.py      # រៀបចំរបាយការណ៍ និងការបញ្ជារបស់ Owner
│   │   └── staff_handlers.py      # គ្រប់គ្រងការលក់ និងការបញ្ជារបស់ Staff (POS)
│   ├── middlewares/               # គ្រប់គ្រង និងពិនិត្យសិទ្ធិអ្នកប្រើប្រាស់ (RBAC)
│   ├── ui/                        # រៀបចំផ្ទាំងរចនាបទ និង Keyboards នៅក្នុង Bot
│   ├── utils/                     # អនុគមន៍ជំនួយទូទៅ (Helper Functions)
│   ├── config.py                  # ឯកសារកំណត់ទម្រង់ប្រព័ន្ធ (Environment Variables)
│   └── main.py                    # កន្លែងប្រមូលផ្តុំ និងបង្កើត Routers របស់ Bot
├── webapp/                        # កូដ Telegram Mini App (React Front-end)
│   └── src/
│       ├── App.jsx                # ផ្ទាំងផ្លាស់ប្តូរទំព័រចម្បង (Router)
│       ├── Dashboard.jsx          # ផ្ទាំងគ្រប់គ្រង និងមើលទិន្នន័យសម្រាប់ Owner
│       ├── POS.jsx                # ផ្ទាំងលក់ទំនិញលឿនសម្រាប់ Staff
│       └── index.css              # ឯកសាររចនាបទ UI របស់ Mini App
├── run_polling.py                 # ឯកសារចម្បងសម្រាប់ចាប់ផ្តើមដំណើរការ Bot (Bootstrap)
├── schema.sql                     # ទម្រង់រចនាសម្ព័ន្ធតារាង Database Tables (DDL)
└── README.md                      # ឯកសារណែនាំពីការដំឡើង និងប្រើប្រាស់គម្រោង

 `````

## 🔄 2. Interaction Lifecycle & Logic Processing Flow
The flowchart below displays how transaction records are captured, parsed, and calculated within the unified state execution architecture inside owner_handlers.py:

---

Code snippet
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