# Data Definitions & Flows — SCN_Flash_MVP

Solution: **SCN_Flash_MVP**  
Environment: **FLASH pre-sorting** (`https://org98aef0f1.crm4.dynamics.com/`) — **development**  
Related: [[Data-Model-SCN-Flash-MVP]]

---

## 1. Business context

The centralized SCN mailbox is the **intake source**. Business requirements include extracting **authorized SCN links** from supplier emails (links that the process is allowed to open/download for SCN content). SharePoint is used for **duplicate checks** and **processing logs**. IQMS is used for **existing-SCN** lookup, applicable **Qualification / Organization** searches, and **New Relevant SCN** creation.

| System | Role in SCN_Flash_MVP |
|---|---|
| **Centralized SCN mailbox** | Intake of supplier SCN emails |
| **Dataverse** (`fps_scn_*` tables) | Process state, extracted fields, child-flow run log |
| **SharePoint** | Duplicate checks and processing logs; PDF / library folder storage |
| **IQMS (Veeva)** | Existing-SCN lookup; Qualification / Organization search; **New Relevant SCN** creation |
| **MGA (MyGenAssist)** | SCN document / field extraction from PDF or authorized links |

> **COMMENT (to be provided):** detailed data-flow diagram, link access model, data mappings, and transfer formats.

---

## 2. System & configuration definitions

### 2.1 Intake mailbox

| Environment | Mailbox | Notes |
|---|---|---|
| **Development** (current) | `flash.presorting@bayer.com` | Used during build / FLASH pre-sorting; value of env var `fps_IncomingMailbox` in this solution |
| **Production** (after deploy) | `Corp._SupplierChangeNotifications@bayer.com` | Target centralized SCN mailbox once deployed to production |

| Env variable | Display | Dev default (solution) |
|---|---|---|
| `fps_IncomingMailbox` | IncomingMailbox | `flash.presorting@bayer.com` |
| `fps_ExcludedEmailSenders` | Excluded Email Senders | vault / Power Automate / MGA / Flash self / portal noreply addresses |
| `fps_ExcludedEmailSubjects` | Excluded Email Subjects | e.g. Bayer Daily Digest; Weekly System Report |
| `fps_NotificationEmailReceiver` | Notification Email Receiver | notification recipients (solution default) |

**Main Flow trigger:** *When a new email arrives in a shared mailbox (V2)* → Office 365 connector on the configured incoming shared mailbox.

### 2.2 SharePoint (duplicate check & logging)

> **Development environment values** (from current solution defaults).  
> **Production URLs — to be filled in after deploy** (highlighted placeholders below).

| Env variable | Display | Development (current) | Production (TBD) |
|---|---|---|---|
| `fps_SharePointSiteURL` | SharePoint Site URL | `https://bayergroup.sharepoint.com/sites/JiaFengTest-FLASHAI` | `🚧 **PROD URL TBD**` |
| `fps_SharePointLibrary` | SharePoint Library | library GUID in solution | `🚧 **PROD library TBD**` |
| `fps_SharePointFolderPath` | SharePoint Folder Path | `/Test FLASH AI Presorting Library/` | `🚧 **PROD folder path TBD**` |
| `fps_SharePointIQMSmap` | SharePoint IQMS map | AISQCMCommunity2 … `/IQMS_Organization` | `🚧 **PROD IQMS map TBD**` |
| `fps_SharePointOrgmap` | SharePoint Org map | AISQCMCommunity2 … `/IQMS_Organization_Mapping` | `🚧 **PROD Org map TBD**` |

Dataverse fields used for SP folder tracking on the mail record: `fps_splibraryfoldername`, `fps_splibraryfolderpath`, `fps_savedpdfname`, `fps_savedpdfcount`.

### 2.3 IQMS

Used for:

- Search **existing SCN** records  
- Resolve applicable **Qualification** / **Organization** (and managers)  
- Create **New Relevant SCN** when categorization requires it  

Primary Dataverse store for IQMS results on the mail record: `fps_iqms_*` columns (see [[Data-Model-SCN-Flash-MVP]]).

### 2.4 Dataverse entities (process data)

| Table | Purpose |
|---|---|
| `fps_scn_supplier_email` | One row per ingested supplier email / SCN case |
| `fps_scn_child_flow_status` | One row per child-flow run (queue → complete/fail) |

Relationship: **1 mail → N child-flow status** via `fps_pk_scnmail_id`.

### 2.5 Authorized SCN links (what this means)

Supplier emails often include **URLs** pointing to SCN documents or portals (not only PDF attachments).  
**“Authorized SCN links”** = the subset of those URLs that Flash is **allowed** to open and use for extraction (domain / pattern / auth rules).

| Topic | Status |
|---|---|
| Which URL patterns are allowed | **TBD** (link access model) |
| Where the link is found (email body, HTML, attachment) | **TBD** |
| How the flow opens the link (auth, download) | **TBD** |

Until the link-access pack is provided, document only the business intent above.

---

## 3. End-to-end process flow (solution flows)

### 3.1 Orchestration overview

```mermaid
flowchart LR
  MB["Shared SCN mailbox<br/>DEV: flash.presorting@bayer.com<br/>PROD: Corp._SupplierChangeNotifications@bayer.com"] --> MF["Main Flow"]
  MF --> DV["Dataverse<br/>fps_scn_supplier_email"]
  MF --> CF1["CF01 DownloadPDF"]
  CF1 --> CF2["CF02 MGA Data Extraction"]
  CF2 --> CF3["CF03 Duplicate Detection"]
  CF3 --> CF4["CF04 IQMS Submission<br/>+ notification"]
  CF4 --> WQS["Whole Qualification Search…<br/>(called by CF04; refining)"]
  CF4 --> CF6["CF06 SharePoint Logging"]
  CF1 --> SP["SharePoint library<br/>(DEV URLs)"]
  CF3 --> SP
  CF6 --> SP
  CF2 --> MGA["MGA extraction"]
  CF4 --> IQMS["IQMS / Veeva"]
  CF4 --> MAIL["Notification email"]
```

> **Placeholder:** replace / extend with the official detailed data-flow diagram when available.

### 3.2 Main Flow

| Item | Value |
|---|---|
| Flow name | **Main Flow** |
| Trigger | New email in shared mailbox (V2) |
| Responsibilities | Filter excluded senders/subjects; create/update `fps_scn_supplier_email`; set `fps_overallprocessingstage`; orchestrate child flows; handle MainFlow Failed |

### 3.3 Child flows (canonical pipeline)

| Flow | State in solution | Responsibility |
|---|---|---|
| **SCN_CF01_DownloadPDF** | Active | Download PDF / ATTA; create SP library folder (also helper **SCN_CF_CreateSPLibraryFolderDownloadPDF**) |
| **SCN_CF02_MGADataExtraction** | Active | Extract SCN fields via MGA (article, org, material, supplier SCN, version flags → `fps_mga_*`) |
| **SCN_CF03_DuplicateDetection** | Active | Duplicate check (SharePoint / prior records); set `fps_isduplicate`, `fps_scncategory` |
| **SCN_CF04_IQMSSubmission** | Active | IQMS existing-SCN / Qualification / Organization search; New Relevant SCN creation; **email notification** (CF05 merged here). Calls qualification/search child flows (below). |
| **SCN_CF05_EmailNotification** | **Disabled / merged into CF04** | Do not run standalone |
| **SCN_CF06_SharePointLogging** | Active | Write processing logs / audit artifacts to SharePoint |

### 3.4 Flows called by CF04 (canonical; still being refined)

These are **in-scope** child/helper flows of the IQMS path — **called from CF04**, not a separate parallel pipeline. Implementation is **still being perfected**.

| Flow | Role |
|---|---|
| `Whole Qualification Search- Cytiva_Updates- Merged_Flow` | Qualification / existing SCN search & related IQMS update paths |
| `SCN_Search_Solution_Working` | Search helper used in IQMS / qualification path |
| `CF_MGA_GetArticleNumber` | MGA article-number helper (when needed on IQMS/MGA path) |

| Flow | Note |
|---|---|
| `test print email body` | Test utility only (not production path) |

### 3.5 Processing stage machine

`fps_overallprocessingstage` tracks Main → CF1…CF6 Queued / Running / Completed / Failed, plus:

- CF3 Duplicate Completed  
- MainFlow Failed  
- CF6 Completed Successfully  

`fps_scncategory`: Duplicate | New SCN Relevant | Not Relevant | Updated | Human Intervention  

Child-flow run log: `fps_scn_child_flow_status` (`fps_childflowname`, `fps_childflowstatus`, timestamps, errors).

---

## 4. Data definitions (logical groups)

### 4.1 Intake / email

| Field (logical) | Meaning |
|---|---|
| `fps_name` | Email Message ID |
| `fps_emailsubject` / `fps_emailbody` | Subject / body |
| `fps_emailreceiveon` | Received time |
| `fps_emailpdfcount` / `fps_haspdf` | Attachment presence / count |
| `fps_suppliername` | Supplier (when resolved) |

### 4.2 Extraction (MGA)

| Field prefix | Meaning |
|---|---|
| `fps_mga_*` | Article number, organization, material name, supplier SCN (full / without version), has-version flag |

### 4.3 Categorization & control

| Field | Meaning |
|---|---|
| `fps_scncategory` | Business outcome category |
| `fps_isduplicate` | Duplicate flag |
| `fps_mainflowrunid` | Correlation ID across Main + child runs |
| `fps_errorcode` / `fps_errormessage` | Failure detail |

### 4.4 IQMS results

| Field prefix | Meaning |
|---|---|
| `fps_iqms_*` | Identifier, SCN number, article/material/org, managers, qualification category/type, result, notification subject/body |

### 4.5 SharePoint / notification

| Field | Meaning |
|---|---|
| `fps_splibraryfoldername` / `fps_splibraryfolderpath` | SP folder for this case |
| `fps_savedpdfname` / `fps_savedpdfcount` | Saved ATTA metadata |
| `fps_notificationemailmessageid` / `fps_notificationsendon` | Outbound notification tracking |

Full column list: [[Data-Model-SCN-Flash-MVP]].

---

## 5. Interfaces (summary)

| From → To | What moves | Mechanism (as implemented) |
|---|---|---|
| Mailbox → Main Flow | New email | Office 365 shared mailbox trigger |
| Main / CF* → Dataverse | Case + stage + extracted fields | Dataverse connector / table updates |
| CF01 / helpers → SharePoint | PDF + folder | SharePoint connector + env vars (DEV URLs today) |
| CF02 → MGA → Dataverse | Extracted SCN attributes | MGA / GenAssist path (details TBD) |
| CF03 → SharePoint / Dataverse | Duplicate decision | SP check + `fps_isduplicate` / category |
| CF04 → IQMS helpers → IQMS → Dataverse / Email | Search / create SCN; notify | CF04 + Whole Qualification Search… (refining); Veeva IQMS API + mail |
| CF06 → SharePoint | Processing log | SharePoint logging flow |

---

## 6. To be provided (open documentation items)

| # | Topic | Status |
|---|---|---|
| 1 | Official **data-flow diagram** (visio / architecture) | **TBD** |
| 2 | **Link access** model (authorized SCN URL patterns; auth; where links appear in the email) | **TBD** |
| 3 | **Data mappings** (email/MGA/IQMS/SP field-level mapping sheet) | **TBD** |
| 4 | **Transfer formats** (payload schemas, file types, API versions, batching) | **TBD** |
| 5 | **Production SharePoint URLs** (site, library, folder, IQMS/Org maps) | **TBD** — placeholders in §2.2 |
