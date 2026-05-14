# SailPoint ISC Governance Program

**Engineer:** Justin Gallimore
**LinkedIn:** [linkedin.com/in/justingallimore](https://www.linkedin.com/in/justingallimore/)
**GitHub:** [github.com/JustinGallimore](https://github.com/JustinGallimore)

---

## What This Project Is

This is Phase 3 of a three phase IAM Engineer portfolio built entirely from scratch in a live SailPoint Identity Security Cloud tenant. Phase 1 built a JML automation pipeline. Phase 2 built a Windows Server 2022 domain controller and AD provisioning pipeline. Phase 3 builds the governance layer on top of everything that came before it.

The goal of this project was to build a production grade identity governance program including an RBAC model, Separation of Duties policies, an access certification campaign, and exportable SOX audit evidence. Everything documented here was built live, not scripted, not mocked, and not copied from a tutorial. The troubleshooting is real. The screenshots are real. The audit reports in the Evidence folder are real exports from a live SailPoint ISC campaign.

---

## Architecture Overview

```
SailPoint Identity Security Cloud (Shared Demo Tenant)
│
├── HR Source: HR_Source_CSV_Lab (Delimited Flat File via SFTP)
│   ├── 6 Identities: JG9001 through JG9006
│   ├── 5 Departments: Engineering, Finance, HR, IT, Marketing
│   └── 5 Entitlements: Finance_Approver, Finance_Requester,
│                        HR_DataEntry, IT_Admin, IT_Auditor
│
├── RBAC Model
│   ├── JG_Engineering_Birthright
│   ├── JG_Finance_Birthright
│   ├── JG_Finance_Approver (elevated)
│   ├── JG_Finance_Requester (elevated)
│   ├── JG_HR_Birthright
│   ├── JG_IT_Birthright
│   └── JG_Marketing_Birthright
│
├── SoD Policies (5 conflict pairs)
│   ├── JG_SoD_Finance_RequestApprove
│   ├── JG_SoD_HR_DataEntry_FinanceApprove
│   ├── JG_SoD_HR_DataEntry_ITAdmin
│   ├── JG_SoD_IT_Admin_FinanceApprove
│   └── JG_SoD_IT_AdminAuditor
│
└── Access Certification Campaigns (2)
    ├── JG_2026_Q2_Access_Review (Manager Campaign)
    └── JG_2026_Q2_Source_Owner_Review (Source Owner Campaign, Completed)
```

---

## Tech Stack

| Tool | Purpose |
|---|---|
| SailPoint Identity Security Cloud | Core IAM platform |
| SailPoint ISC Governance Module | RBAC, SoD, Certifications |
| HR CSV Source (Delimited Flat File) | Identity data source |
| SFTP Server (local Windows 11) | File transport for CSV source |
| GitHub | Portfolio documentation and evidence storage |

---

## What Was Built

### RBAC Model

Seven roles built using the Standard role type with automated assignment criteria. Five birthright roles use an Identity Attribute criteria rule that fires automatically when an identity's department attribute matches the role's configured value. No manual assignment is needed. The moment an identity is created with department set to Finance, the JG_Finance_Birthright role is granted without human intervention.

Two elevated Finance roles, JG_Finance_Approver and JG_Finance_Requester, were built without automatic assignment criteria. These roles represent elevated access that requires governance controls and serve as the two sides of the primary SoD conflict pair.

One real world troubleshooting moment was documented during role criteria configuration. The Values field in the assignment criteria builder requires the value to be confirmed as a tag by pressing Enter before the form will save. This behavior is not documented prominently and trips up anyone configuring criteria for the first time.

### Separation of Duties Policies

Five SoD conflict pairs built in the SailPoint ISC policy engine. Each policy defines two lists of access items where no single identity should hold access from both lists simultaneously.

**Navigation note:** The SoD policy builder is not accessible through the standard Admin navigation menu in this tenant configuration. After investigating the Admin mega menu, attempting direct URL navigation, consulting the SailPoint built in AI assistant, and searching entitlements, the policy builder was located through the Search navigation in the top bar by typing policies. This path is confirmed working and bookmarked.

SoD policies in SailPoint ISC operate at the entitlement level, not the role level. To support the policies, the HR CSV source was updated with a groups column assigning five entitlements across the six identities. After reaggregation SailPoint discovered all five entitlements automatically and they became available for use in policy configuration.

Each policy includes a business justification, policy owner, violation owner set to Manager, mitigating controls, and correction advice. Every field is filled because in a real SOX audit the why matters as much as the what.

The five conflict pairs with their business justifications:

**Finance Request vs Approval:** No identity should be able to both submit and approve the same payment. Prevents self-approval of financial transactions.

**HR Data Entry vs Finance Approval:** No identity should be able to enter employee records and also approve financial transactions. Prevents unauthorized payroll manipulation.

**HR Data Entry vs IT Admin:** No identity should hold both HR data entry and system administrator access. Prevents modification of HR records alongside unrestricted system access.

**IT Admin vs Finance Approval:** No identity should hold both IT administrative access and Finance approval authority. Prevents privileged users from approving their own financial transactions.

**IT Admin vs IT Auditor:** No identity should be able to administer systems and audit those same systems. Prevents covering tracks after unauthorized changes.

### Access Certification Campaign

Two campaigns were built to demonstrate real world governance decision making and to document what happens when identity data is incomplete.

**Manager Campaign (JG_2026_Q2_Access_Review):** Built first. A Manager Campaign routes review tasks to the manager of each identity being reviewed. Because the HR CSV source does not have a manager attribute populated, the campaign was unable to route review tasks for the JG identities. The campaign launched successfully with 112 reviewers picked up from the shared tenant population but none of the JG identity tasks were routable. This is a real enterprise scenario. Missing manager attributes are one of the most common causes of certification campaign failures and the documentation here reflects that honestly.

**Source Owner Campaign (JG_2026_Q2_Source_Owner_Review):** Built as the solution. A Source Owner Campaign routes review tasks to the owner of the source that identities belong to. By scoping this campaign to HR_Source_CSV_Lab and routing tasks to vijay as the source owner, all five active JG identities appeared correctly in the review queue with zero shared tenant noise.

Review decisions made during the campaign:

| Identity | Name | Entitlement | Decision | Reason |
|---|---|---|---|---|
| JG9001 | James Carter | IT_Admin | Certified | Systems Engineer in IT, correct access |
| JG9002 | Maria Santos | Finance_Requester | Certified | Financial Analyst in Finance, correct access |
| JG9003 | Derek Williams | IT_Auditor | Certified | Systems Administrator, auditor role by design |
| JG9005 | Marcus Thompson | Finance_Approver | Revoked | SoD conflict with Finance_Requester per JG_SoD_Finance_RequestApprove |
| JG9006 | Emily Johnson | HR_DataEntry | Certified | HR Specialist, correct access |

The Finance_Approver revocation on JG9005 includes a documented comment stating the SoD conflict, the conflicting identity, the policy name, and the compliance basis. That comment is preserved in the Campaign Remediation Status Report in the Evidence folder.

### SOX Audit Evidence

Four CSV reports exported from the completed campaign and stored in the Evidence folder of this repository.

**Campaign Status Report:** Overall campaign metrics showing completion percentage, reviewer activity, and timeline.

**Certification Signoff Report:** The primary SOX artifact. Documents that a designated reviewer formally reviewed and signed off on all access decisions within the campaign scope.

**Campaign Composition Report:** Documents the full scope of the review including which identities and entitlements were evaluated.

**Campaign Remediation Status Report:** Documents which access was revoked and the remediation actions taken. Contains the Finance_Approver revocation record for JG9005 with the full SoD justification comment.

---

## Current Status

Phase 3 build is complete. All four sections are finished and documented.

| Section | Status |
|---|---|
| RBAC Model | Complete |
| SoD Policies | Complete |
| Access Certification Campaign | Complete |
| SOX Audit Evidence | Complete |

---

## Key IAM Concepts Demonstrated

**Birthright Access:** Automatic role assignment triggered by identity attributes at hire. No manual provisioning required.

**Role Based Access Control:** Structured access model where permissions are attached to roles rather than individuals, enabling consistent provisioning and clean deprovisioning.

**Separation of Duties:** Governance control that prevents a single identity from holding conflicting access combinations that would allow bypassing approval processes or concealing unauthorized activity.

**Access Certification:** Formal periodic review process where designated reviewers make documented decisions on active access. Core SOX compliance requirement.

**Source Owner Campaign:** Certification campaign type that routes review tasks to the owner of the source system rather than requiring manager attribute data. Practical solution when identity data is incomplete.

**Manager Campaign:** Standard certification campaign type that routes review tasks to the manager of each identity. Requires manager attribute populated on identities to function correctly.

**Audit Evidence:** Exportable reports from completed certification campaigns that serve as documented proof of governance activity for SOX auditors.

**Entitlement Discovery:** The process of SailPoint automatically registering new access items from a source after aggregation. Demonstrated here by adding a groups column to the CSV source and reaggregating to produce five new entitlements.

---

## Repo Structure

```
sailpoint-governance-program/
├── README.md
├── Walkthrough.md
├── Screenshots/
│   ├── 01_Phase3_ISC_dashboard_start.png
│   ├── 02_Phase3_identity_list_verified.png
│   └── ... (59 screenshots total)
└── Evidence/
    ├── JG_2026_Q2_Source_Owner_Review_Campaign_Status_Report.csv
    ├── JG_2026_Q2_Source_Owner_Review_Certification_Signoff_Report.csv
    ├── JG_2026_Q2_Source_Owner_Review_Campaign_Composition_Report.csv
    └── JG_2026_Q2_Source_Owner_Review_Campaign_Remediation_Status_Report.csv
```

---

## Related Projects

**Phase 1: JML Automation Pipeline**
Built a complete Joiner Mover Leaver automation pipeline in SailPoint ISC using a CSV HR source, identity profiles, lifecycle states, and workflow triggers across five department OUs.

**Phase 2: AD Provisioning Pipeline**
Engineered a SailPoint ISC to Active Directory provisioning pipeline on Windows Server 2022 including Virtual Appliance migration across two hypervisors, IQService TLS configuration, and Joiner workflow validation. Includes full TLS troubleshooting documentation covering IQTrace log analysis across six potential failure points.

---

*Built by Justin Gallimore | IAM Engineer Portfolio*
*[LinkedIn](https://www.linkedin.com/in/justingallimore/) | [GitHub](https://github.com/JustinGallimore)*
