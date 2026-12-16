# Data Model — SCN_Flash_MVP

Solution: **SCN_Flash_MVP** (v1.0.0.5)  
Environment: **FLASH pre-sorting** (`https://org98aef0f1.crm4.dynamics.com/`)  
Publisher prefix: **fps**

Scope: custom tables and solution-created fields only. Excludes system columns (`owner*`, `created*`, `modified*`, `statecode`, `statuscode`, …) and the platform `emailaddress` column.

## Overview

Two custom tables:

| Logical name | Display name | Role |
|---|---|---|
| `fps_scn_supplier_email` | scn_supplier_email | Email / SCN master record |
| `fps_scn_child_flow_status` | scn_child_flow_status | Child-flow execution log |

```mermaid
erDiagram
  fps_scn_supplier_email ||--o{ fps_scn_child_flow_status : "fps_pk_scnmail_id"
  fps_scn_supplier_email {
    guid fps_scn_supplier_emailid PK
    string fps_name "EmailMessageID"
    string fps_emailsubject
    memo fps_emailbody
    datetime fps_emailreceiveon
    picklist fps_overallprocessingstage
    picklist fps_scncategory
    string fps_mainflowrunid
  }
  fps_scn_child_flow_status {
    guid fps_scn_child_flow_statusid PK
    string fps_name "ChildFlowRunID"
    lookup fps_pk_scnmail_id FK
    picklist fps_childflowname
    picklist fps_childflowstatus
    string fps_mainflowrunid
  }
```

## Relationship

`fps_scn_supplier_email` **1 — N** `fps_scn_child_flow_status`  
via `fps_pk_scnmail_id` → `fps_scn_supplier_emailid`  
Cascade delete: **RemoveLink**

---

## `fps_scn_supplier_email` (scn_supplier_email)

| Logical name | Display | Type | Required |
|---|---|---|---|
| `fps_scn_supplier_emailid` | PK_SCNMail_ID | primarykey | system |
| `fps_name` | EmailMessageID | nvarchar | required |
| `fps_emailsubject` | EmailSubject | nvarchar | required |
| `fps_emailbody` | EmailBody | ntext | none |
| `fps_emailreceiveon` | EmailReceiveOn | datetime | required |
| `fps_emailpdfcount` | EmailATTACount | int | recommended |
| `fps_haspdf` | HasATTA | bit (Yes/No) | none |
| `fps_savedpdfcount` | SavedATTACount | int | recommended |
| `fps_savedpdfname` | SavedATTAName | nvarchar | none |
| `fps_mainflowrunid` | MainFlowRunID | nvarchar | required |
| `fps_overallprocessingstage` | OverallProcessingStage | picklist | required |
| `fps_scncategory` | SCNCategory | picklist | none |
| `fps_isduplicate` | IsDuplicate | bit | none |
| `fps_errorcode` | ErrorCode | nvarchar | none |
| `fps_errormessage` | ErrorMessage | ntext | none |
| `fps_suppliername` | SupplierName | nvarchar | none |
| `fps_splibraryfoldername` | SPLibraryFolderName | nvarchar | none |
| `fps_splibraryfolderpath` | SPLibraryFolderPath | nvarchar | none |
| `fps_notificationemailmessageid` | NotificationEmailMessageID | nvarchar | none |
| `fps_notificationsendon` | NotificationSendOn | datetime | none |
| `fps_mga_materialno` | MGA_ArticleNumber | ntext | none |
| `fps_mga_site` | MGA_Organization | nvarchar | none |
| `fps_mga_trademark` | MGA_MaterialName | nvarchar | none |
| `fps_mga_supplierscnno` | MGA_SupplierSCNFull | nvarchar | none |
| `fps_mga_supplierscnwithoutversion` | MGA_SupplierSCNWithoutVersion | nvarchar | none |
| `fps_mga_hasversionnumber` | MGA_HasVersionNumber | bit | none |
| `fps_iqms_identifier` | IQMS_Identifier | nvarchar | none |
| `fps_iqms_scnnumber` | IQMS_SCNNumber | nvarchar | none |
| `fps_iqms_articlenumber` | IQMS_ArticleNumber | ntext | none |
| `fps_iqms_materialname` | IQMS_MaterialName | nvarchar | none |
| `fps_iqms_organization` | IQMS_Organization | nvarchar | none |
| `fps_iqms_organizationmanager` | IQMS_OrganizationManager | nvarchar | none |
| `fps_iqms_qualificationmanager` | IQMS_QualificationManager | nvarchar | none |
| `fps_iqms_qualificationcategory` | IQMS_QualificationCategory | nvarchar | none |
| `fps_iqms_qualificationtype` | IQMS_QualificationType | nvarchar | none |
| `fps_iqms_result` | IQMS_Result | nvarchar | none |
| `fps_iqms_notificationemailsubject` | IQMS_NotificationEmailSubject | nvarchar | none |
| `fps_iqms_notificationemailbody` | IQMS_NotificationEmailBody | ntext | none |

### `fps_overallprocessingstage`

New → CF1–CF6 Queued / Running / Completed / Failed; also CF3 Duplicate Completed, MainFlow Failed, CF6 Completed Successfully.

### `fps_scncategory`

Duplicate | New SCN Relevant | Not Relevant | Updated | Human Intervention

---

## `fps_scn_child_flow_status` (scn_child_flow_status)

Description: *log for child flow processing infor and status*

| Logical name | Display | Type | Required |
|---|---|---|---|
| `fps_scn_child_flow_statusid` | PK_ChildFlowStatusID | primarykey | system |
| `fps_name` | ChildFlowRunID | nvarchar | required |
| `fps_pk_scnmail_id` | FK_SCNMail_ID | lookup → supplier_email | required |
| `fps_mainflowrunid` | MainFlowRunID | nvarchar | required |
| `fps_childflowname` | ChildFlowName | picklist | none |
| `fps_childflowstatus` | ChildFlowStatus | picklist | none |
| `fps_queuedon` | QueuedOn | datetime | none |
| `fps_startedon` | StartedOn | datetime | none |
| `fps_completedon` | CompletedOn | datetime | none |
| `fps_errorcode` | ErrorCode | nvarchar | none |
| `fps_errormessage` | ErrorMessage | ntext | none |
| `fps_resultdetail` | ResultDetail | nvarchar | none |

### `fps_childflowname`

| Value | Label | Status |
|---|---|---|
| 700000000 | SCN_CF01_DownloadPDF | active |
| 700000001 | SCN_CF02_MGADataExtraction | active |
| 700000002 | SCN_CF03_DuplicateDetection | active |
| 700000003 | SCN_CF04_IQMSSubmission | active (includes former CF05 email notification) |
| 700000004 | SCN_CF05_EmailNotification | **will be disabled** (merged into CF04) |
| 700000005 | SCN_CF06_SharePointAuditLogging | active |

### `fps_childflowstatus`

Pending | Queued | Running | Completed | Failed
