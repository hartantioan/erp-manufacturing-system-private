⭐ Portfolio Entry (Laravel ERP System – Private Project)
Project: Custom ERP System for a Porcelain Manufacturing Company (Private)

Tech Stack: Laravel, MySQL, Bootstrap/Tailwind (if used), REST API, Node.js (ZKLib), Excel Import/Export, Raw SQL, jQuery/Livewire (if used)

Overview

A fully customized ERP system designed to support the entire porcelain manufacturing workflow — from accounting, production, approval processes, inventory, user management, document handling, reporting, all the way to delivery and design workflow.
The system replaces traditional paper-based processes with automated digital modules and provides real-time reporting and document generation.

My Role

I worked as a Laravel full-stack developer on a small engineering team of two, directly contributing to system development from the start of the project.
My responsibilities included adding new modules, extending existing features, optimizing performance, collaborating with the lead programmer, and supporting hardware/technical troubleshooting for users.

Key Contributions & Features I Developed
1. Document Workflow & Data Relationships

Implemented complex document relationship trees that track a document’s journey from creation → production → delivery.

Built new Laravel models and relational structures to support different document flows.

Ensured data integrity rules so users cannot duplicate or use invalid data.

2. Excel Integration (Import & Export)

Developed Excel import modules for various master data using template validation.

Built Excel export features for accounting and production reports.

Ensured compatibility with user workflows and standardized formats.

3. Access Control & Menu Rules

Implemented role-based and permission-based menu filtering to control which users can access specific modules.

Added restrictions to ensure certain data or documents can only be viewed/edited by authorized roles.

4. Printing & Document Generation

Developed printing functionality for A4 documents and specialized invoice paper formats.

Improved template management to maintain consistent formatting across modules.

5. Production & Accounting Modules

Helped integrate various production processes with accounting flows.

Built reporting tools that link data from production → finance → delivery.

6. Designer Module

Created a module to help the design team manage designer data, including capability sorting and document tracking.

7. Optimization & Code Quality

Refactored older logic to maintain clean MVC structure.

Added documentation and comments to make the system easier for future developers.

Used raw SQL (Raw Query Builder) to optimize heavy reports and improve load times.

8. Attendance Integration (Prototype)

Developed an attendance feature using Node.js + ZKLib to read data from biometric devices.

Synced attendance logs into the database to be used in HR dashboards and future reporting.

Integrated HR attendance data into the main ERP dashboard.

9. Dashboard Development

Created dashboards that display employee attendance, production metrics, and related reports.

Collaborated with another programmer to connect HR data with the main ERP system.

10. Hardware & User Support

Assisted company users with hardware troubleshooting to keep the ERP system running smoothly
(device issues, network problems, printing setup, etc.).

Challenges & Solutions

Handling highly complex data relationships across production, accounting, and delivery — solved by designing clear relational models and document trees.

Slow Excel or report performance — optimized using raw SQL and better indexing in MySQL.

Managing menu permissions for many departments — solved with dynamic role/permission logic in Laravel.

Integrating biometric devices — implemented Node.js middleware to sync attendance logs reliably.

Impact

Improved internal workflow efficiency across multiple departments (design, production, accounting, delivery).

Reduced manual paperwork through automated document printing and digital workflows.

Enabled departments to generate fast Excel-based reports.

Provided a scalable codebase for continuous feature expansion.

Note

This project is part of a private internal system. Source code and internal screenshots cannot be shared due to company policy.
