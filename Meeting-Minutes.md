## Week 5: May 9, 2026 - Project Realignment
 * Attending: Loun Navy, Noeng Kakada, Soa Panha, Ang Sinin, Sam Bron

* Status: Phase 2 Audit

* Decisions Made:

* Selected the [Telegram Bot-Smart_Stock] mockup.

* Reset the repository to remove leaked API keys.

* Finalized Node.js as the backend language.

* Action Items:

* [Sam Bron] to finish the Wiki setup.

*[Loun navy] to link the first 3 Issues to the Project Board.

📝 Week 6: Meeting Minutes (English Version)
## Week 6: 16 May 2026 - Sprint 1 Technical Setup & Architecture
** Attending: Loun Navy, Noeng Kakada, Soa Panha, Ang Sinin, Sam Bron

* Status: Sprint 1 Planning & Technical Architecture

* Decisions Made:

* Manager Assigned: [Loun Navy] is designated as the Project/Task Manager for this sprint.

* Database Requirement: Confirmed that the bot cannot run on memory alone; a persistent database must be defined and integrated immediately.

* Bot Structure: Agreed to fix and clarify the project structure and backend logic to ensure everything is correct.

* Feature Focus: Prioritized the core inventory management system (គ្រប់គ្រងស្តុក).

* Action Items (Roles & Assignments):

* [Loun Navy] (Manager): Monitor overall tasks, update progress on the Project Board, and link assigned tasks in GitHub.

* [Soa Panha]: Assigned to Quality Assurance (QA) to audit code and documentation quality.

* [Ang Sinin] & [Sam Bron]: Assigned to Development (Dev) tasks to assist with initial setup.

* [Panha]: Specifically assigned to fix the project's README.md file.

* [Noeng Kakada]: Assigned to research/setup the Node.js runner environment (nanox node / runtime execution).
# Week 7 User stories
### Software Requirements Specification (SRS)
**Project Name:** [Smart-Stock-Bot]
**Date:** May 23, 2026
**Document Version:** v1.0

---
1. Target User Personas
This section defines the core user groups identified during the discovery phase.
 1.1 Persona: Seller(ខាងបុគ្គលិក និងមេហាងតាមសាខា)

* **Description:**អ្នកដែលនៅប្រឈមមុខនឹងការរាប់អីវ៉ាន់ ឆែកស្តុក និងធ្វើបច្ចុប្បន្នភាពទិន្នន័យទំនិញចូល-ចេញរាល់ថ្ងៃ។
* **Key Attributes:** [មិនសូវមានពេលច្រើនទេ ចង់បានអីលឿនៗ ចុចប៊ូតុងប៉ាច់ៗ រាយការណ៍ស្តុកភ្លាមៗ មិនចង់វាយអក្សរវែង។]

* **Interview Cohort:**
* **User A: kakada** [មេហាង/Branch Manager - ហត់រឿងផ្ទៀងបញ្ជីចុងខែ]
* **User B: bron** [បុគ្គលិកគិតលុយ/Cashier - ខ្លាចវាយលេខខុសពេលមនុស្សណែន]
* **User C:sinin** [បុគ្គលិកឃ្លាំង/Stock Clerk - ហត់រឿងរត់ទៅមើលអីវ៉ាន់ខូច]

 1.2 Persona: Buyer (ខាងភ្ញៀវ ឬអ្នកមកទិញឆែកអីវ៉ាន់)

* **Description:** អ្នកដែលចង់ដឹងថាអីវ៉ាន់មានលក់អត់ តម្លៃប៉ុន្មាន ឬចង់រកមើលនៅសាខាផ្សេងទៀតពេលហាងជិតខ្លួនអស់ស្តុក។
* **Key Attributes:** ចង់បានព័ត៌មានច្បាស់ៗ ឆែកតាមទូរស័ព្ទដៃ រហ័សទាន់ចិត្ត មិនចង់ចាំយូរ។
* **Interview Cohort:**

* **User A:Panha** [ភ្ញៀវមកទិញផ្ទាល់/Walk-in Customer]
* **User B:navy** [អ្នកទិញអីវ៉ាន់យកទៅលក់បន្ត/B2B Buyer]
* **User C:chana** [បុគ្គលិកសម្របសម្រួលរវាងសាខា]

---

 2. User Interview Insights & Pain Points

*Derived from raw interview data collected on May 23, 2026.*

 2.1 Seller Insights

* **User A:** "រាល់ថ្ងៃហ្នឹងហត់ជាងគេរឿងរាប់អីវ៉ាន់ និងផ្ទៀងលេខចុងខែហ្នឹងហ្មងបង។ លេខខុសគ្នាតិចតួច រាវរកឡើងវិលក្បាល ចំណាយពេលរាប់ម៉ោង។ បើ Bot អាចលោតប្រាប់ពេលអីវ៉ាន់សល់ក្រោម ១០គ្រាប់គឺដឹងតែអ៊ែមហ្មង។"
* **User B:** "ពេលខ្លះភ្ញៀវណែនហាង ដៃវាយផង ភ្នែកមើលភ្ញៀវផង អាចនឹងច្រឡំដៃវាយលេខខុសចូលប្រព័ន្ធ។ ចង់បានប៊ូតុង 'លុបចោល' ឬ Reset អីចឹងទៅ ចុចភ្លាម វាយឡើងវិញភ្លាម មិនបាច់ភ័យខ្លាចទិន្នន័យខូច។"
* **User C:** "រាល់ដងបើមានអីវ៉ាន់ខូច ឬហួសដេត គឺត្រូវសរសេរចូលក្រដាស ឬប្រាប់ក្នុងគ្រុប Telegram រង់ចាំគេកាត់ស្តុកចេញ។ បើ Bot ថ្មីហ្នឹង មានមុខងារឲ្យថតរូបទំនិញខូចផ្ញើចូលហ្មង គឺស្រួលខ្លាំង ចំណេញពេល។"

 2.2 Buyer Insights

* **User A:** "រាល់ដងបើចង់ដឹងថាអីវ៉ាន់សល់អត់ ត្រូវដើរទៅមើលធ្នើរផ្ទាល់ ឬរង់ចាំបុគ្គលិកបើកម៉ាស៊ីនឆែក។ ពេលខ្លះក្នុងម៉ាស៊ីនឃើញសល់ ដល់ដើរទៅយកស្រាប់តែអស់រលីង ធ្វើឱ្យខាតពេល និងខកចិត្តខ្លាំង។"
* **User B:** "ខ្ញុំចង់វាយរកទំនិញជា 'ឈ្មោះអីវ៉ាន់' ស្រួលជាង ព្រោះកូដទំនិញខ្លះវាវែងពេកចាំអត់អស់ទេ។ លុះពេលវាយរកឃើញហើយ ចង់ឱ្យលោតប្រាប់ភ្លាមថា សល់ប៉ុន្មានគ្រាប់ និងតម្លៃប៉ុន្មាន។"
* **User C:** "បើករណីអីវ៉ាន់នៅសាខាយើងអស់រលីងហ្មង ខ្ញុំចង់ឱ្យ Bot បង្ហាញប្រាប់ភ្លាមៗថា 'នៅសាខាជិតៗយើងណាមួយមានសល់ខ្លះ' ដើម្បីងាយស្រួលប្រាប់ភ្ញៀវ ឬផ្ទេរអីវ៉ាន់មកឱ្យគាត់។"

---

3. Functional Feature Summary

This section translates user needs into high-level features, structured by user role.

3.1 Buyer Features

| Feature ID | Feature Name | Description | Priority (High/Med/Low) |
| --- | --- | --- | --- |
| **REQ-B01** | [Real-time Stock Check] | As a Buyer, I want to [type the product name or item code] so that I can [immediately see the price and quantity left without waiting.]. | High |
| **REQ-B02** | [Neighbor Branch View] | As a Buyer, I want  [the bot to show stock levels of neighboring branches when an item is out of stock here] so that I can [transfer or guide the customer.]. | Medium |

| **REQ-B03** | [Khmer Language Interface] | As a Buyer, I want  [the bot to speak in Khmer] so that I can [easily read and use it without language barriers.]. | Low |

 3.2 Seller Features

| Feature ID | Feature Name | Description | Priority (High/Med/Low) |
| --- | --- | --- | --- |
| **REQ-S01** | [Damaged Stock Report via Photo] | As a Seller, I want to report damaged items by sending a photo and quantity to the bot so that the inventory updates accurately without paperwork. | High |
| **REQ-S02** | [Instant Cancel/Reset Button] |As a Seller (Manager), I want to receive an automatic alert when stock hits below 10 units so that I can request a reorder on time. | High |

| **REQ-S03** | [Automated Low Stock Alert] |As a Seller, I want a "Cancel" button during inputs so that I can instantly wipe out a typo and re-enter data without locking the bot. | Medium |

---

 4. Next Steps & Traceability

* [ ] Map features to technical sprint tasks.
* [ ] Create UI/UX wireframes for high-priority features (REQ-B01, REQ-S01).
* [ ] Validate requirements layout with engineering team.

---

# 📜 Week 12: Final Project Delivery & Sign-off Record

- **Timestamp:** June 27, 2026
- **Project Context:** SmartStockBot - Final Launch Audit
- **Instructor:** Chum Pharino
- **Timeline Constraint:** LAUNCH DAY (0 Weeks Remaining)

---

👥 1. Corporate Team Roster & Sign-off Status
The Virtual Company hereby confirms the absolute frozen state of the production codebase. All technical assets hosted under the GitHub Organization have been verified as functionally compliant with the course deployment guidelines:

* **Loun Navy** (Project Manager) -> [SIGNED OFF]
* **Noeng Kakada** (Lead Developer) -> [SIGNED OFF]
* **Soa Panha** (Backend & DB Engineer) -> [SIGNED OFF]
* **Ang Sinin** (QA Lead / Security Auditor) -> [SIGNED OFF]
* **Sam Bron** (UI/UX Developer) -> [SIGNED OFF]

---

🚀 2. Pre-Audit Deployment Deployment Manifest
The production runtime environment has been successfully decoupled from individual developer workstations and local tunnels:

1. **Active Staging Instance:** Successfully deployed on production cloud container runtime.
2. **Database Integrity:** Supabase physical production instances cleared of historical test entries, running live atomic constraints.
3. **Secrets Isolation:** Verified 100% decoupling of development environments; production bot tokens isolated securely inside remote host panels.
4. **Vulnerability Shielding:** Verified operational functionality of mutex status hooks preventing structural double-clicks (Race Conditions) and payload text sanitation arrays.

---

 🏁 3. Final Milestone Acceptance Checklist
* [x] **Production Link Presence:** Live bot handle deployed inside the primary repository `README.md`.
* [x] **Zero Open Code Artifacts:** 100% of feature branches, hotfixes, and pull requests reviewed, approved, and merged into the `main` branch.
* [x] **Wiki Synchronization:** Physical ERDs and structural flowcharts verified as fully traceable to live system behaviors.