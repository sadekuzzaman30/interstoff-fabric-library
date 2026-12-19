# Fabric Development Library: full project guide

Handover of the whole working session, written so it can be reused in another project.
Prepared on 14/12/2026 from the session record and the source code.

## Contents
1. How to use this file
2. Project brief and context
3. Session history and decisions
4. Architecture and folders
5. Database
6. Roles and business rules
7. Modules
8. Graphical instructions (design system, diagrams, screen wireframes)
9. Install, deploy, backup
10. Testing, open items, lessons
11. Original brief (verbatim)

---

## 1. How to use this file

Attach this file in the new project and start with the prompt below. Replace the parts in `[ ]`.

```
Read the attached project guide. I want to build [new software name] for [department].
Reuse its architecture, rules, design system and staged approval process.
What is different from the guide: [new modules, fields, roles].
First give me: architecture, ER diagram, table structure, wireframes, folder structure, roadmap.
Wait for my approval before writing code. Build one module at a time, test it, then ask approval.
Do not invent textile standards, buyer limits, approvals or data.
```

| Part of this guide | Reusable as is | Change for a new project |
|---|---|---|
| Stack, folders, login, roles, audit, soft delete, backup, deployment | Yes | Names only |
| Revision locking and approval workflow | Yes, for any controlled record | Status names, sample types |
| Design system and screen patterns | Yes | Title, colour if wanted |
| Fabric tables, validation ranges, test list | No | Replace with the new subject's fields |

---

## 2. Project brief and context

| Item | Detail |
|---|---|
| Software | Interstoff Digital Fabric Development Library |
| Department | Knit Dyeing and Textile R&D |
| Owner | R&D Manager (knitted fabric R&D), team of 17 |
| Objective | One database to store, search, analyse and track developed fabrics from development to buyer approval |
| Requested stack | Python, Streamlit, PostgreSQL, SQLAlchemy |
| Access wanted | One link the team can open in Chrome from anywhere |
| Working language | Banglish with English technical terms for chat; English screens and reports |

**Working method that was followed:** design first, then one module at a time, each tested in code and in a browser, and each approved before the next.

---

## 3. Session history and decisions

| Stage | Delivered | Owner decision |
|---|---|---|
| 1. System design | Architecture, ER diagram, tables, wireframe, folders, roadmap | Approved |
| 2. Foundation | Database, migrations, login, roles, user management, sample data | Approved |
| Module A | Fabric master: add, edit, delete, restore, swatch, table and gallery | Approved |
| Modules B and C | Technical specification, revisions, comparison | Approved |
| Modules D and E | Buyer approval and testing records | Approved |
| Module F (bulk conversion) | Not built | **Dropped by owner: not needed** |
| Module G | Smart search and similar fabric search | Approved |
| Module H | Dashboard, Excel and PDF export, Excel import | Approved |
| Deployment | Cloud setup file, backup and restore, deployment guide | Approved (cloud) |
| Prototype | Clickable HTML demo with sample data | Shown before installation |

Notes:
- The brief had no Module D. "Buyer submission and approval" was proposed as Module D.
- The `bulk_orders` table exists in the database but no screen uses it.
- "Bulk converted fabrics" on the dashboard was left out together with Module F.

---

## 4. Architecture and folders

```mermaid
flowchart LR
  U["User in Chrome"] -->|HTTPS| S["Streamlit app<br/>pages + components"]
  S --> V["validators<br/>input rules"]
  S --> SV["services<br/>business rules + permission checks"]
  SV --> ORM["SQLAlchemy models"]
  ORM --> DB[("PostgreSQL<br/>constraints + lock triggers")]
  SV --> FS[("Private file storage<br/>swatch, lab report")]
  SV --> R["Excel / PDF export"]
  SV --> B["Backup zip"]
```

Layer rule: screens never touch the database directly for writes. Every write goes through `services/`, which checks the user's role again.

| Library | Version used | Purpose |
|---|---|---|
| Python | 3.13 on server (3.11 or newer on PC) | Language |
| streamlit | 1.68.0 | Web screens |
| SQLAlchemy | 2.1.10 | Database access |
| alembic | 1.20.1 | Database migrations |
| psycopg[binary] | 3.3.10 | PostgreSQL driver |
| bcrypt | 5.1.0 | Password hashing |
| python-dotenv | 1.2.3 | Settings file |
| pillow | 12.3.0 | Image checking |
| openpyxl | 3.1.5 | Excel |
| reportlab | 5.0.1 | PDF |

```
fabric-library/
├── app.py                 login and navigation
├── config/settings.py     DATABASE_URL, STORAGE_DIR
├── db/                    base, models/, migrations/, guards (triggers), audit, seed
├── auth/                  security (passwords), permissions (role matrix)
├── services/              users, fabrics, revisions, approvals, testing, search,
│                          reports, excel_io, backup
├── validators/fabric.py   input rules
├── storage/files.py       safe file saving
├── components/            revision_views, approval_views, test_views
├── pages/                 dashboard, library, approvals, testing, search,
│                          import_export, account, admin
├── scripts/               create_admin, backup, restore
├── tests/                 48 automated tests
├── docs/                  INSTALL.md, DEPLOY.md
├── render.yaml            cloud setup
└── requirements.txt, .env.example, .streamlit/config.toml
```

---

## 5. Database

```mermaid
erDiagram
  USERS ||--o{ FABRIC_REVISIONS : develops
  USERS ||--o{ AUDIT_LOG : makes
  BUYERS ||--o{ FABRICS : has
  FABRICS ||--|{ FABRIC_REVISIONS : "has revisions"
  FABRIC_REVISIONS ||--|{ FABRIC_YARNS : uses
  FABRIC_REVISIONS ||--o{ WASH_RESULTS : measures
  FABRIC_REVISIONS ||--o{ ATTACHMENTS : stores
  FABRIC_REVISIONS ||--o{ SUBMISSIONS : "sent to buyer"
  FABRIC_REVISIONS ||--o{ TEST_RECORDS : tested
  TEST_RECORDS ||--o{ ATTACHMENTS : "lab report"
  FABRIC_REVISIONS ||--o{ BULK_ORDERS : "unused"
```

Every table has an integer `id` primary key.

| Table | Columns | Rules |
|---|---|---|
| users | name(100), email(150), password_hash, role, is_active | email unique; role is Admin, R&D Manager or R&D Engineer |
| buyers | name(100), is_active | name unique |
| fabrics | fabric_code(20), buyer_id, buyer_holder(100), fabric_name(150), fabric_type, is_deleted | code unique; type Solid, AOP or YD |
| fabric_revisions | fabric_id, rev_no, developer_id, rev_date, change_note, construction(100), composition(200), gsm, finished_width, machine_gauge, machine_dia, stitch_length, dyeing_process, finishing_route, chemical_refs, is_locked | unique (fabric_id, rev_no); gsm, width, stitch length > 0 |
| fabric_yarns | revision_id, yarn_count(30), count_system, fibre(60), percentage, stitch_length | 0 < percentage <= 100; system Ne or Denier |
| wash_results | revision_id, parameter(40), before_value, after_value, unit | unique (revision_id, parameter) |
| attachments | revision_id, test_id, kind, file_name, storage_key | storage_key unique |
| submissions | revision_id, sample_type, submitted_on, status, buyer_comment, decided_on, is_deleted | status Pending, Approved, Rejected or Resubmit |
| test_records | revision_id, test_type, method, result, unit, min_req, max_req, verdict, test_date, lab, is_deleted | verdict Pass, Fail or empty |
| bulk_orders | revision_id, order_ref, first_production_date, status, bulk parameters | not used |
| audit_log | user_id, action, table_name, record_id, changed_at | who changed what |
| backups_log | run_at, result, file_key | backup record |

**Lock triggers:** PostgreSQL itself refuses any update or delete of a locked revision, and any insert, update or delete of its yarn and wash rows. A screen bug cannot overwrite history.

**Migrations:** `0001_initial_schema`, then `0002_soft_remove` (adds `is_deleted` to submissions and test_records). Apply with `python -m alembic upgrade head`.

---

## 6. Roles and business rules

| Action | Admin | R&D Manager | R&D Engineer |
|---|---|---|---|
| Add fabric, revision, test | Yes | Yes | Yes |
| Edit a draft revision | Any | Any | Own only |
| Submit to buyer | Any | Any | Own revision |
| Record Approved, Rejected, Resubmit | Yes | Yes | No |
| Reopen a decision | Yes | No | No |
| Delete fabric | Any | Any | Own, never locked |
| Restore | Yes | No | No |
| Remove wrong test or pending submission | Yes | Yes | No |
| Excel import, Excel and PDF export | Yes | Yes | No |
| Users and backup | Yes | No | No |

**Record rules**
- Fabric ID is automatic: `FDL-YYYY-NNNN`, year taken from the development date. A database lock stops two users getting the same ID.
- The first revision is **Rev 0**.
- A change to a locked record means a new revision. History is never overwritten.
- A new revision copies specification and yarns, not wash results, and locks the previous one. A note is required.
- Submitting to a buyer locks that revision.
- Delete only hides the record.
- Once a fabric has more than one revision, only Manager or Admin can change buyer, holder, name or type.
- The same buyer name in different capitals is treated as one buyer.
- The last active Admin cannot be removed.

```mermaid
stateDiagram-v2
  [*] --> Draft: add fabric or new revision
  Draft --> Draft: edit
  Draft --> Locked: submit to buyer or create next revision
  state Locked {
    [*] --> Pending
    Pending --> Approved
    Pending --> Rejected: comment required
    Pending --> Resubmit: comment required
  }
```
A locked revision that was never submitted has no approval status.

**Input validation** (limits only catch typing mistakes; they are not textile standards)

| Field | Required | Accepted range |
|---|---|---|
| Buyer, buyer holder, fabric name, type, construction, composition | Yes | length limits as in section 5 |
| Development date | Yes | not in the future |
| GSM | Yes | 50 to 800 |
| Finished width (inch) | Yes | 5 to 130 |
| Machine gauge, machine dia (inch) | No | 3 to 60 |
| Stitch length (mm) | No | 0.5 to 20 |
| Yarn rows | At least one | percentages total exactly 100 |

**Security**
- Passwords: 8 characters or more, letters mixed with numbers or symbols, maximum 72 bytes, stored as bcrypt hashes.
- 5 wrong logins block that email for 5 minutes.
- Images: JPG or PNG up to 5 MB, re-encoded, resized to 1600 px, saved under random names.
- Lab reports: PDF up to 10 MB, or JPG/PNG up to 5 MB. PDFs are download only.
- Excel export writes typed text as text so it cannot run as a formula.

---

## 7. Modules

### A. Fabric master
Fields: Fabric ID, Buyer Name, Buyer Holder, Fabric Name, Fabric Type, Construction, Composition, Yarn (count, system, fibre, %, yarn stitch length), Machine Gauge, Machine Dia, GSM, Finished Width, Stitch Length, Development Date, Swatch image. Add, edit, delete, restore.

### B. Technical specification
Yarn-wise composition, knitting and machine parameters, dyeing process, finishing route, chemical and special finishing references, before and after wash.

| Wash parameter | Unit | Before wash | After wash | Range |
|---|---|---|---|---|
| GSM | g/m2 | Yes | Yes | 50 to 800 |
| Width | inch | Yes | Yes | 5 to 130 |
| Shrinkage length | % | No | Yes | -30 to 30 |
| Shrinkage width | % | No | Yes | -30 to 30 |
| Spirality | % | No | Yes | -30 to 30 |

Shrinkage is entered negative, extension positive.

### C. Development history
Timeline newest first, developer and date on each revision, side by side comparison of any two revisions with numeric difference and "show only changes".

### D. Buyer submission and approval
Sample types: Lab sample, Lab dip, Strike-off, Handloom, Fit sample fabric, Bulk approval sample, Other.
- The same sample type cannot be pending twice on one revision.
- Submission date: from revision date to today. Decision date: from submission date to today.
- Approval rate = approved / decided submissions. Pending ones are not counted.
- Lead time = submission date to decision date, in days.

### E. Testing records

| Test | Unit |
|---|---|
| GSM | g/m2 |
| Shrinkage length, Shrinkage width | % |
| Color fastness: washing, rubbing dry, rubbing wet, perspiration | grade 1 to 5 |
| Color fastness to light | grade 1 to 8 |
| Pilling | grade 1 to 5 |
| Bursting strength | kPa, psi or kgf/cm2 |

Pass or Fail is calculated **only** from the buyer minimum and maximum entered. With neither, it shows "No requirement". Tests can be added to locked revisions.

### G. Smart search
- Criteria: Fabric ID, Buyer, Type, Construction, Composition words, Yarn Count (`30` finds 30/1 and 30/2), GSM from and to, Approved only.
- Similar fabric: against an existing fabric or a new buyer requirement.

```
score = matching parameters / parameters given (equal weight)
parameters: Type, Construction, Composition, Yarn Count, Gauge, GSM
GSM matches when |candidate - target| <= target x tolerance %   (default 5%, slider 0 to 20)
order: highest score, then closest GSM, then Fabric ID
```
Composition matching ignores order and punctuation. The score is a shortlist aid; confirm on the physical swatch and test results.

### H. Dashboard and reporting
- Filters: development date from and to, buyer.
- KPIs: developed fabrics, buyers, submissions, pending, approval rate %, average days to decision, oldest pending, test records, failed tests.
- Excel report sheets: Summary, Fabrics, Buyer-wise, Monthly, Submissions, Tests.
- PDF: management summary, and a one-fabric specification sheet. PDF prints English text only.

### Excel import
Columns: `Buyer Name, Buyer Holder, Fabric Name, Fabric Type, Construction, Composition, GSM, Finished Width (inch), Machine Gauge, Machine Dia (inch), Stitch Length (mm), Development Date`, then `Yarn 1 Count, Yarn 1 System, Yarn 1 Fibre, Yarn 1 %` repeated up to Yarn 4.
- Download the template, fill, upload, check, import.
- All rows or none. Errors are shown with the row number.
- Date DD/MM/YYYY. Maximum 2000 rows and 5 MB.
- Duplicate = same buyer, name, construction, composition, GSM and date.

---

## 8. Graphical instructions

There are two looks. **The software** uses Streamlit's standard components with a sidebar. **The prototype** is a hand-made HTML page with top tabs, used only to show the workflow.

### 8.1 Software look (as built)

| Element | Setting |
|---|---|
| Layout | Wide, left sidebar navigation |
| Primary colour | `#1F4E79` (buttons, Excel headers) |
| Page title | Browser tab "Interstoff Fabric Library" |
| Toolbar | Minimal; error details hidden from users |
| Buttons | One filled primary button per form; others outlined |
| Messages | Green success after save, red error with exact problem, blue info for empty states |
| Dates | DD/MM/YYYY |
| Upload limit | 10 MB |

`.streamlit/config.toml`:
```toml
[theme]
primaryColor = "#1F4E79"
[client]
showErrorDetails = false
toolbarMode = "minimal"
[browser]
gatherUsageStats = false
[server]
maxUploadSize = 10
```

### 8.2 Prototype design tokens (use these for a custom web front end)

| Token | Light | Dark | Use |
|---|---|---|---|
| bg | `#f4f6f9` | `#10151c` | Page background |
| card | `#ffffff` | `#19212b` | Cards, tables, inputs |
| fg | `#17202b` | `#e8edf3` | Text |
| mute | `#5b6878` | `#9aa8b8` | Labels, help text |
| line | `#d9e0e8` | `#2d3947` | Borders |
| accent | `#1f4e79` | `#7fb2e0` | Primary button, active tab, bars |
| on | `#ffffff` | `#0d1620` | Text on accent |
| soft | `#e7eef6` | `#22303f` | Notice box, changed row |
| ok | `#1d7a4a` | `#62c28e` | Approved, Pass |
| warn | `#96630a` | `#e0ae55` | Pending, Resubmit |
| bad | `#b3342d` | `#ee857d` | Rejected, Fail, Delete |

| Element | Specification |
|---|---|
| Heading font | Space Grotesk 500/700 |
| Body font | Inter 14px, line height 1.5 |
| Heading sizes | H1 20px, H2 18px, H3 14px |
| Content width | Maximum 1040px, centred, side gutter 16px |
| Card | 1px border, radius 8px, padding 12px |
| Input and button | radius 6px, padding 7px 10px, visible focus outline |
| Status tag | Pill, 1px border in status colour, 12px bold. Always show the word, not colour only |
| Table | Header 12px muted, cell padding 8px 10px, scrolls sideways on phone, tabular numbers |
| KPI tile | Number 26px bold, label 12px muted; auto-fit grid, minimum 140px |
| Form grid | Auto-fit, minimum 170px per field; label above input |
| Gallery card | Swatch 84px high, minimum card width 180px |
| Phone | Everything stacks; no page-level sideways scroll |

Sample swatch (knit-like texture without a photo):
```css
.sw{height:84px;border-radius:6px;background-color:var(--c);background-size:8px 10px;
  background-image:linear-gradient(60deg,transparent 40%,#0003 41% 55%,transparent 56%),
                   linear-gradient(-60deg,transparent 40%,#fff3 41% 55%,transparent 56%)}
```

### 8.3 Navigation map

```mermaid
flowchart TD
  L["Login"] --> D["Dashboard"]
  D --- F["Fabric Library"]
  F --> ADD["Add fabric"]
  F --> DT["Fabric detail"]
  DT --> EDIT["Edit"]
  DT --> T1["Technical specification"]
  DT --> T2["Revision history"]
  DT --> T3["Compare revisions"]
  DT --> T4["Buyer approval"]
  DT --> T5["Testing"]
  D --- AP["Approvals"]
  D --- TE["Testing"]
  D --- SS["Smart Search"]
  D --- AC["My Account"]
  D --- IM["Excel Import - Admin, Manager"]
  D --- AD["Admin: users, backup"]
```

### 8.4 Screen wireframes (software)

**Login**
```
                +------------------------------------+
                |  Interstoff Digital Fabric         |
                |  Development Library               |
                |  Email     [_____________________] |
                |  Password  [_____________________] |
                |  [============ Log in ==========]  |
                +------------------------------------+
```

**Common frame**
```
+----------------+----------------------------------------------+
| Dashboard      |  PAGE TITLE                        [Action]  |
| Fabric Library |                                              |
| Approvals      |  filters                                     |
| Testing        |  summary numbers                             |
| Smart Search   |  table / tabs / form                         |
| My Account     |                                              |
| Excel Import   |                                              |
| Admin          |                                              |
| Name - Role    |                                              |
| [Log out]      |                                              |
+----------------+----------------------------------------------+
```

**Dashboard**
```
[Developed from] [Developed to] [Buyer v]
( Fabrics )   ( Buyers )        ( Submissions )  ( Pending )
( Approval %) ( Avg days )      ( Oldest )       ( Tests )
[ Bar: buyer-wise development ]  [ Bar: monthly development ]
[ Table: approval status      ]  [ Table: fabric types      ]
[ Table: buyer performance                                  ]
[ Table: pending submissions, oldest first (top 10)         ]
[ Table: failed tests                                       ]
[ Download Excel report ]        [ Download PDF summary ]
```

**Fabric Library**
```
Fabric Library                                   [+ Add fabric]
( ) Show deleted records                          (Admin only)
[ Search ID, name, buyer, construction, composition, count   ]
[Buyer v]   [Fabric Type v]   [Construction v]   GSM o------o
12 fabric(s)
| Table | Gallery |
 Fabric ID | Buyer | Holder | Name | Type | Construction | ... | Approval
 [Open a fabric v]                                      [Open]

Gallery: 4 cards per row, 12 per page
 +--------+ +--------+ +--------+ +--------+
 | swatch | | swatch | | swatch | | swatch |
 | ID     | | ID     | | ID     | | ID     |
 | info   | | info   | | info   | | info   |
 | [Open] | | [Open] | | [Open] | | [Open] |
 +--------+ +--------+ +--------+ +--------+
```

**Add or edit fabric**
```
[Buyer Name v ]      [Buyer Holder     ]   [Fabric Name    ]
[New buyer name]     [Development Date ]   [Fabric Type v  ]
[Construction            ]   [Composition                   ]
[GSM] [Width] [Gauge] [Dia] [Stitch length]
Yarn details (editable grid, add rows)
 Count | System | Fibre | % | Yarn SL
[ Upload swatch image ]
[Save]  [Cancel]
```

**Fabric detail**
```
<- Back to library
FDL-2026-0001 - Fabric name
Revision 0 - Draft - Developed by ...
+-------------+-----------------------------------+
|   swatch    |  Parameter          | Value       |
|   image     |  Buyer, holder, type, ...         |
+-------------+-----------------------------------+
[Spec sheet PDF] [Find similar fabrics] [Edit] [Delete v]
| Technical specification | Revision history | Compare revisions | Buyer approval | Testing |
```

**Detail tabs**

| Tab | Content, top to bottom |
|---|---|
| Technical specification | Yarn table, machine parameters, process texts, before/after wash table with change, expandable edit form |
| Revision history | Expandable "+ New revision" (reason, date), timeline cards newest first |
| Compare revisions | Two revision selectors, "show only changes", table: Parameter, Rev A, Rev B, Difference, Changed |
| Buyer approval | Submission table, "+ New submission" with lock warning, decision form (Manager, Admin) |
| Testing | Test table, "+ Add test result" (revision, test, unit, result, min, max, method, lab, date, report), report download |

**Approvals**
```
Approvals        [Buyer v]
( Pending ) ( Approval rate ) ( Avg days ) ( Oldest pending )
[ Pending | Approved | Rejected | Resubmit | All ]
table of submissions
[Update a submission v] -> [Decision v] [Date] [Comment] [Save decision]
```

**Testing**
```
Testing          [Buyer v] [Test v] [Verdict v]
n record(s), n failed
table of tests
[Open a test record v] -> download / attach report / remove wrong entry
```

**Smart Search**
```
[ Criteria | Similar fabric ]
Criteria:  [Fabric ID] [Buyer v]       [Type v]
           [Construction v] [Composition] [Yarn count]
           [GSM from] [GSM to]         [ ] Approved only
Similar:   ( ) existing fabric  ( ) new buyer requirement
           [GSM tolerance slider]      [Minimum matches slider]
Result table + [Open]
```

**Excel Import:** download template, upload, check result, preview table, Import button.
**My Account:** current password, new password twice.
**Admin:** user table, tabs "Add user" and "Edit user", backup download button.

### 8.5 Prototype screens

| Prototype | Software | Difference |
|---|---|---|
| Top tabs, "View as" role selector | Sidebar, real login | No login in prototype |
| First revision is Rev 1 | First revision is Rev 0 | Follow Rev 0 |
| Dashboard with 5 tiles and CSS bars | 8 tiles, charts, tables, export | Simplified |
| Data lost on reload | Saved in PostgreSQL | Demo only |
| Excel import explained in text | Working import | Demo only |

Prototype link (private to the owner until shared): https://claude.ai/code/artifact/434d06ed-7fd5-4534-b7ce-4850f0c5db87

### 8.6 UI rules to keep in any new project
1. Every list has search, filters and a clear empty message.
2. Destructive actions need a second confirmation.
3. Say why something is blocked (locked, not your draft).
4. Show "Not entered" for blank values, never a guessed value.
5. Show the count with every percentage (2 of 4 decided).
6. Put the summary numbers above the detail tables.

---

## 9. Install, deploy, backup

### One PC (testing)
Install Python 3.11+ and PostgreSQL 14+. In pgAdmin or psql:
```sql
CREATE ROLE fabric_user LOGIN PASSWORD 'choose-a-strong-password';
CREATE DATABASE fabric_library OWNER fabric_user;
```
In the project folder (Windows):
```
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
copy .env.example .env        (then put your database password in .env)
python -m alembic upgrade head
python -m scripts.create_admin        (real use)
   or  python -m db.seed              (demo data only)
python -m streamlit run app.py        -> http://localhost:8501
```
`.env`:
```
DATABASE_URL=postgresql+psycopg://fabric_user:CHANGE_ME@localhost:5432/fabric_library
STORAGE_DIR=storage_data
```
Never load demo accounts into the live database. Do not expose a PC installation to the internet.

### Cloud (anywhere access)
Render, using `render.yaml`: PostgreSQL (0.1c-256mb, 1 GB) and a web service (0.5c-512mb) with a 5 GB disk for files, Singapore region, database reachable only from the app, `alembic upgrade head` runs before each deploy, health check `/_stcore/health`.

Estimated cost when checked during this project: about US$14.55 per month (web 7, database 6, database storage 0.30, disk 1.25). Check current prices before buying. Free plans lose uploaded files and expire the database.

Steps in short: company GitHub private repository, upload code, Render "New Blueprint", deploy, create the first Admin, add users, test from a phone. Full steps are in `docs/DEPLOY.md`.

### Backup and recovery
- Admin page: "Download full backup" (all tables and files in one zip), or `python -m scripts.backup`.
- Restore only into a new, empty, migrated database: `python -m scripts.restore <file>`.
- The zip contains buyer data and password hashes. Keep it on a company computer.

---

## 10. Testing, open items, lessons

### Checked
48 automated tests passed. Browser checks passed for add, edit, delete, restore, swatch, revisions, approvals, testing, search, export downloads, Excel import and backup download. Backup and restore into an empty database worked.

### Not tested
Windows installation, a real Render deployment, and 17 users at once on the 512 MB server.

### Open items

| Item | Who |
|---|---|
| Sample of the current development Excel, to map import columns | R&D |
| IT or management approval for cloud storage of buyer data | R&D Manager |
| Should wash results be allowed late on a locked revision? Current rule: no | R&D Manager |
| Update the Stage 1 design document to match what was built | Developer |

### Lessons for the next project
- Do not clear the whole Streamlit session when the user is logged out; it erases the login form input.
- Pin library versions that exist on the public package index, and test with a fresh environment.
- In the yarn grid, check the first cell saved before pressing Save.
- Put locking rules in the database as well as in the code.
- Re-check the user's role inside every write function, not only on the screen.
- Never let the software assume a buyer limit or a textile standard.

---

## 11. Original brief (verbatim)

```
PROJECT: INTERSTOFF DIGITAL FABRIC DEVELOPMENT LIBRARY
Act as a Senior Full-Stack Developer, Textile R&D Expert and Database Architect.
I want to build a professional, fully functional web-based Fabric Development Library Software for a Knit Dyeing and Textile R&D Department.
1. BUSINESS OBJECTIVE
Create a centralized digital database to store, manage, search, analyze and track all developed fabrics from initial development to buyer approval and bulk production.
2. MAIN MODULES
Module A: Fabric Master Database
•	Fabric ID: 
•	Buyer Name 
•	Buyer Holder.
•	Fabric Name and Fabric Type (Solid/AOP/YD).
•	Fabrics Construction  
•	Composition.
•	Yarn Count and Machine Gauge.
•	 GSM
•	 Finished Width.
•	Stitch Length.
•	Development Date 
•	Fabric Swatch Image Upload.
There should be an 'Add' option in the main module so I can click it and manually enter the data mentioned above
Also, please make sure there's a way to delete button an entry if there's a mistake.
Module B: Technical Specification
•	Yarn-wise composition.
•	Knitting construction.
•	Machine parameters.
•	Dyeing process.
•	Finishing route.
•	Chemical and special finishing references.
•	Shrinkage, Spirality and Width.
•	Before Wash vs After Wash parameters.
Module C: Development History
•	Multiple revisions for each Fabric ID.
•	Revision-wise GSM, construction and process changes.
•	Developer name and revision date.
•	Previous revision comparison.
•	Never overwrite historical technical records.
Module E: Testing Records
•	GSM test.
•	Shrinkage test.
•	Color fastness.
•	Pilling.
•	Bursting strength.
•	Testing date and laboratory report attachment.
Module F: Bulk Conversion
•	Bulk order reference.
•	Buyer.
•	First bulk production date.
•	Bulk status.
•	Bulk technical parameters.
•	Development vs bulk comparison.
Module G: Smart Search
•	Search by Fabric ID.
•	Search by Buyer.
•	Search by Construction.
•	Search by Composition.
•	Search by GSM range.
•	Search by Yarn Count.
•	Search by Fabric Type.
•	Similar fabric search.
Module H: Dashboard & Reporting
•	Total developed fabrics.
•	Buyer-wise fabric development.
•	Bulk converted fabrics.
•	Monthly development trends.
•	PDF and Excel export.
3. TECHNICAL REQUIREMENTS
•	Use Python and Streamlit for the initial version.
•	Use PostgreSQL for the database.
•	Use SQLAlchemy for database operations.
•	Use a modular and scalable architecture.
•	Support Excel import/export.
•	Support multiple users.
•	Implement role-based access control.
•	Admin, R&D Manager and R&D Engineer roles.
•	Add database backup and recovery.
•	Add input validation and error handling.
•	Store images and documents securely.
4. UI DESIGN
Create a modern, professional textile industry management interface.
Use:
•	Sidebar navigation.
•	Professional dashboard.
•	Fabric image gallery.
•	Search and filter panels.
•	Technical data tables.
•	Fabric detail pages.
•	Revision history timeline.
•	Responsive layout.
5. DEVELOPMENT APPROACH
Do not generate the entire application in one response.
First provide:
1.	Complete system architecture.
2.	Database ER diagram.
3.	Database table structure.
4.	User interface wireframe.
5.	Project folder structure.
6.	Development roadmap.
Then develop each module separately and integrate them.
6. IMPORTANT INSTRUCTIONS
•	This must be a working application, not just a static dashboard.
•	All CRUD operations must work.
•	Data must persist in the database.
•	Fabric ID must be unique.
•	Revision history must be preserved.
•	Provide sample textile data.
•	Include installation and deployment instructions.
•	Write clean, maintainable code.
Start by designing the architecture and database schema. Wait for my approval before proceeding to the next development stage.

AI Softwear ta make akta link dibe jekhane amrwa jekono jayga theke crom broser e dhuke direct site e dhukte pari.
```
