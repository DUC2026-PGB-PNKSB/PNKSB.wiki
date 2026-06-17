# 🧪 SmartStockBot - Comprehensive Test Matrix (Week 11 Logs)

This page documents the official quality assurance testing dossier for **SmartStockBot** executed under Phase 4 (Quality & Delivery) stabilizer protocols. A total of 15 distinct boundary analysis, negative input injection, and happy path scenarios have been processed against our staging environment to ensure production readiness.

---

## 📊 1. Core Testing Pyramid & Coverage Metrics

* **Unit Testing Layer:** Input validation sanitizers and calculation parsing algorithms localized within `bot/handlers/`.
* **Integration Testing Layer:** Live state synchronization matrices and automated row constraint validations inside Supabase database tables.
* **End-to-End (E2E) Journey:** Simulated point-of-sale loops tracking user paths from catalog rendering up to secure transaction verification.

---

## 📋 2. Automated & Manual QA Verification Board (15 Distinct Cases)

| Test ID | System Target Context | Input / Action Trigger | Expected Behavioral Assertion | Actual Behavior | Status |
| :--- | :--- | :--- | :--- | :--- | :---: |
| **TC-01** | User Security State | Unauthorized Telegram handle presses structural buttons | Rejects access, locks workflow loop, prevents data leaks | As expected | **PASS** |
| **TC-02** | Initial Boundary | User context executes `/start` command | Initializes active user state, renders localized main menu | As expected | **PASS** |
| **TC-03** | Payload Injection | Entering alphabetical text string during phone validation | Core regex catches input, displays error alert, retains input state | As expected | **PASS** |
| **TC-04** | Input Sanitization | Submitting empty space text payload into dynamic inputs | Rejects empty string arrays, issues warning, avoids database commit | As expected | **PASS** |
| **TC-05** | Happy Path View | Pressing `🔍 ស្វែងរក / ពិនិត្យស្តុក` keyboard layout | Queries active state logs, structural loop returns grid catalog | As expected | **PASS** |
| **TC-06** | Hardware Button Map | Pressing `📷 ស្កេនបាកូដ` operational key | Activates device camera listener hook within Telegram UI | As expected | **PASS** |
| **TC-07** | Payload Injection | Sending alphabetical/emoji characters to `AWAITING_QUANTITY` | Validates data type, rejects non-integer strings, drops process | As expected | **PASS** |
| **TC-08** | Boundary Analysis | Inserting negative quantity integer value (e.g., `-15`) | Detects constraint breach (`int <= 0`), stops execution loop | As expected | **PASS** |
| **TC-09** | Race Condition | Multi-clicking (Double-Click) confirmation key under 1 sec | Processes first background data packet; second click throws alert | As expected | **PASS** |
| **TC-10** | State Hijacking | Pressing global menu key during an active transaction loop | Gracefully retains/safely intercepts command to protect active cache | As expected | **PASS** |
| **TC-11** | Supabase Integrity | Deleting a record currently flagged inside active item locks | Foreign key constraint triggers rollback, preventing data corruption | As expected | **PASS** |
| **TC-12** | Excel Generation | Triggering `📥 ទាញយកជា Excel` administrative workflow | Serializes active ledger tables, compiles payload, drops .xlsx binary | As expected | **PASS** |
| **TC-13** | Happy Path Checkout | Executing total cycle from point-of-sale to final settlement | Decrements physical store inventory units, logs structural cash flows | As expected | **PASS** |
| **TC-14** | Error Resilience | Intentionally causing unexpected network timeout triggers | Bot catches failure matrix, displays fallback notice, drops application crash | As expected | **PASS** |
| **TC-15** | Environment Security | Terminating all local developer terminals (Localhost offline) | Cloud container manages tasks autonomously, achieving 100% operational uptime | As expected | **PASS** |

---

## 🛠️ 3. Hotfix Documentation Ledger (Resolving Historical Failures)

### 🚨 Resolved Asset Vulnerability: Quantity Type Injections (TC-07 / TC-08)
During early staging runs, passing random string arguments or negative values directly into structural inventory update blocks resulted in backend database exceptions. 

To address this, the active message state routing filter has been stabilized using explicit input type sanitation guards before passing values to our service layers:

```python
# Localization: bot/handlers/staff_handlers.py or owner_handlers.py
if not message.text.isdigit() or int(message.text) <= 0:
    await message.answer(
        text="❌ **កំហុសទិន្នន័យ៖** សូមបញ្ជាក់ចំនួនទំនិញជាលេខវិជ្ជមានពេញ (ឧទាហរណ៍៖ 1, 5, 10)។"
    )
    return  # Terminate step execution safely while maintaining active state