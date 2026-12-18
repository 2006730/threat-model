# threat-model
built a local OWASP Juice Shop lab, Asset Inventory, Data-Flow Diagram (DFD),STRIDE Threat Model, and Rules of Engagement (RoE)
Task 02: Legal Scope, Asset Inventory & Threat Model
Authorized Lab Dossier
Intern Name: Yadatikalpana
Student ID: RAB-2026-DA0650A14A
Batch: BATCH-DEC-2026
Domain: Cybersecurity & Ethical Hacking
Date: December 18, 2026
1. Lab Setup, Written Authorization & Scope
Written Authorization
I, Yadatikalpana, confirm that all security testing activities documented for this task are strictly self-authorized for educational and internship purposes under RabTech Academy. Testing is performed exclusively on an intentionally vulnerable application hosted locally on my personal Windows machine (localhost / 127.0.0.1). No external networks or third-party systems are targeted.
Scope Definition
In-Scope Targets (Explicitly Permitted):
Application: OWASP Juice Shop v20.5.0
URL / IP: http://localhost:3000 (Loopback [http://127.0.0.1:3000](http://127.0.0.1:3000))
Host Environment: Local Node.js runtime (v24.18.0) on personal Windows laptop (win32 x64)
Out-of-Scope Targets (Strictly Prohibited):
All external/public websites and cloud services
RabTech Academy portals, servers, and infrastructure
Home Wi-Fi router, gateway, and any other devices on the local area network (LAN)
Any third-party APIs or external links referenced inside Juice Shop (e.g., Alchemy Web3 endpoints, external GitHub links)
2. Authorized Lab Asset Inventory
Asset Name
IP / URL
Owner / Environment
Trust Boundaries
Identities / Roles
Data Classes
Likely Attack Surfaces
OWASP Juice Shop Web Application (v20.5.0)
http://localhost:3000 (127.0.0.1:3000)
Yadatikalpana / Local Windows Machine
Chrome Browser (Untrusted Client)  Node.js/Express Server (localhost:3000)
Anonymous Guest, Registered Customer, Administrator
Public (product catalog, reviews), Confidential (user credentials, JWT tokens, basket/order history)
Login & registration forms, product search bar, URL query parameters, cookies/HTTP headers
Juice Shop REST APIs
http://localhost:3000/rest/*, http://localhost:3000/api/*
Yadatikalpana / Local Node.js Process
Client HTTP requests  Backend API middleware & authorization layer
Unauthenticated user, Authenticated JWT user, Admin JWT user
Confidential (account profiles, payment/wallet data, order receipts)
Basket manipulation endpoints, authentication endpoints, file upload/download routes
Local SQLite Database
data/juiceshop.sqlite (internal local file)
Yadatikalpana / Local Filesystem
Backend Express Server  Local Database Engine
Application Server Process (no direct external network access)
Confidential (hashed/stored credentials, product records, transaction logs)
SQL Injection via unsanitized search or login parameters

3. Data-Flow Diagram (DFD)
You can paste this text diagram directly into your document (or recreate the boxes in draw.io / Canva / Word Shapes):
Plaintext
+-----------------------------------+
|      External Entity: User        |
|   (Chrome Browser on Windows)     |
+-----------------+-----------------+
                  |
                  |  HTTP Requests (GET / POST / JSON)
                  |  Credentials, Search Queries, JWT Cookies
                  v
- - - - - - - - - - - - - - - - - - - - - - - - - - - -
            TRUST BOUNDARY (Client <-> Server)
- - - - - - - - - - - - - - - - - - - - - - - - - - - -
                  |
                  v
+-----------------------------------+
|   Process: OWASP Juice Shop App   |
|  (Node.js / Express on Port 3000) |
+-----------------+-----------------+
                  |
                  |  SQL Queries / Read & Write Data
                  v
+-----------------------------------+
|      Data Store: SQLite DB        |
|     (data/juiceshop.sqlite)       |
+-----------------------------------+
4. STRIDE Threat Model & Risk Register
STRIDE Category
Threat & Abuse Case
Risk Level
Ranked Mitigation
S — Spoofing
An attacker bypasses login or forges a weak JSON Web Token (JWT) to impersonate an administrator account.
High
Enforce strong, secret-key JWT signing, validate tokens server-side on every request, and implement proper session expiration.
T — Tampering
An attacker injects malicious SQL in the search/login bar (SQL Injection) or modifies basket price/quantity parameters during checkout.
Critical
Use parameterized queries / prepared statements for all database access and enforce server-side price and quantity validation.
R — Repudiation
A malicious user performs unauthorized actions (modifying orders or admin settings) with no audit trail to prove who performed them.
Medium
Enable centralized, tamper-evident logging recording user ID, timestamp, IP address, and action for all sensitive endpoints.
I — Information Disclosure
Sensitive user data, internal file paths, or verbose stack traces are exposed in API responses or error messages.
High
Sanitize API responses to return only required fields, disable verbose error stack traces in production, and enforce strict access controls.
D — Denial of Service
An attacker sends excessive unrate-limited requests to login, search, or file endpoints, exhausting CPU/memory on the Node.js process.
Medium
Implement API rate limiting, request payload size limits, and server-side pagination.
E — Elevation of Privilege
A regular customer manipulates API paths or object IDs (IDOR) to access /admin routes or view/edit another user's shopping basket.
Critical
Enforce strict Role-Based Access Control (RBAC) and verify resource ownership on the server for every API call.



5. Rules of Engagement (RoE)
Authorization: Testing is self-authorized strictly for local educational lab work on http://localhost:3000 (127.0.0.1:3000).
Test Windows: December 18, 2026 – December 25, 2026 (off-peak personal study hours, local execution only).
Exclusions & Restrictions:
No scanning, probing, or attacking any IP address other than 127.0.0.1 / localhost.
No Denial of Service (DoS), flooding, or heavy automated stress-testing that could crash the host machine.
No testing of external third-party links or cloud services.
Evidence Handling:
All screenshots, HTTP request/response notes, and logs are stored in a dedicated local folder on the tester's laptop.
Any personal identifiers or local credentials must be redacted before publishing proof documents.
Escalation & Stop Conditions:
Stop testing immediately if system instability occurs, CPU/memory spikes abnormally, or unexpected network traffic attempts to leave localhost.
If any out-of-scope system is accidentally reached, halt immediately, close the connection, and document the incident without further interaction.
Signed: Yadatikalpana
Date: December 18, 2026

http://localhost:3000/#/
