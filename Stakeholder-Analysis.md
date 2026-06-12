# Stakeholder Analysis - Smart_Stock Project

This document outlines the key stakeholders influencing the development of the `Smart_Stock` Telegram Bot, mapping their power, interest, and our tailored management strategies to ensure project success.

 📊 Stakeholder Matrix

| Stakeholder | Power (H/L) | Interest (H/L) | Role / Engagement Context |
| :--- | :---: | :---: | :--- |
| **SME Owner** | High | High | **Primary Sponsor:** Signs off on business logic and inventory rules. |
| **End User** | Low | High | **Target Audience:** SME staff and customers utilizing the bot daily. |
| **Instructor** | High | Low | **Academic Auditor:** Evaluates technical quality, Git workflow, and architecture. |
| **Telegram API** | High | Low | **External Infrastructure:** Dictates technical and rate-limiting constraints. |

---

 📈 Management Strategy Implementation

### 👑 1. SME Owner (Manage Closely)
* **Objective:** Keep the owner aligned with software features without overwhelming them with source code.
* **Action:** Provide high-level progress updates inside the GitHub Wiki during milestone audits and demonstrate Figma prototypes for verification.

 👥 2. End User (Keep Informed & Satisfied)
* **Objective:** Ensure maximum adoption by focusing on user experience.
* **Action:** Prioritize intuitive Inline Keyboards to prevent text entry errors. The QA engineer will run continuous user-simulation tests to keep bot response times under 2 seconds.

 🎓 3. Course Instructor (Keep Satisfied & Monitor)
* **Objective:** Achieve full compliance with the course syllabus and grading criteria.
* **Action:** Maintain an immaculate GitHub Project Board with custom fields (Priority, Category, Week/Sprint). Enforce clean Git branching strategies and prevent any credential or token leaks.

 🤖 4. Telegram API Platform (Monitor & Adapt)
* **Objective:** Mitigate risks related to external API uptime and platform constraints.
* **Action:** Isolate API configuration settings inside standard `.env` variables and design robust error handlers inside the Node.js source code to manage platform rate limits effectively.