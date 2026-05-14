# Phase 3 Walkthrough: SailPoint Governance Program

**Project:** sailpoint-governance-program  
**Engineer:** Justin Gallimore  
**Date:** May 2026  
**LinkedIn:** [linkedin.com/in/justingallimore](https://www.linkedin.com/in/justingallimore/)  
**GitHub:** [github.com/JustinGallimore](https://github.com/JustinGallimore)  

This walkthrough documents every step of building an enterprise governance program inside SailPoint Identity Security Cloud from scratch. Every screenshot was taken live during the build. Every troubleshooting moment is documented honestly because that is what real IAM work looks like.

---

## Table of Contents

1. [Environment Verification](#section-1-environment-verification)
2. [RBAC Model Design and Build](#section-2-rbac-model-design-and-build)
3. [Separation of Duties Policies](#section-3-separation-of-duties-policies)
4. [Access Certification Campaign](#section-4-access-certification-campaign)
5. [SOX Audit Evidence](#section-5-sox-audit-evidence)

---

## Section 1: Environment Verification

Before building anything, the first step is confirming the tenant is live and all identities are in good shape. A governance program built on top of broken identity data produces unreliable results.

---

### Step 1: ISC Dashboard Confirmed Active

![ISC Dashboard Start](Screenshots/01_Phase3_ISC_dashboard_start.png)

The SailPoint ISC tenant is live and showing an active home dashboard. Pending certifications, managed non-employees, and pending tasks are all visible confirming the tenant is fully operational. This is the before state for the entire Phase 3 build.

---

### Step 2: Identity List Verified

![Identity List Verified](Screenshots/02_Phase3_identity_list_verified.png)

All six JG identities are confirmed present in the tenant. Five are showing Active lifecycle state. JG9004 Sarah Mitchell is showing Terminated, which is a real governance finding that will surface during the certification campaign as an identity with no active access entitlements. That terminated status is not an error. It is a deliberate part of the governance story.

---

### Step 3: Identity Attributes Confirmed

![Identity Attributes Verified JG9001](Screenshots/03_Phase3_identity_attributes_verified_JG9001.png)

JG9001 James Carter is open showing fully populated identity attributes. Department is IT, title is Systems Engineer, lifecycle state is Active, and the identity profile is HR_CSV_Lab_Identity_Profile. All attributes are clean and coming from the HR CSV source. This confirms the source data is reliable before building roles on top of it.

---

## Section 2: RBAC Model Design and Build

RBAC stands for Role Based Access Control. Instead of assigning access to each person one item at a time, you build a role that represents a job function and attach the right access to it. Anyone who holds that job gets the role automatically. When they leave or change roles the access follows without manual intervention.

The goal of this section is to build seven roles covering five departments plus two elevated Finance roles that will be used in the SoD conflict simulation.

---

### Step 4: Roles Page Before Creation

![Roles Page Before Creation](Screenshots/04_Phase3_roles_page_before_creation.png)

The Roles page is showing 40 existing roles from other users on the shared tenant. None of these are mine. By the end of this section there will be seven new JG prefixed roles clearly identifiable as my work.

---

### Step 5: JG IT Birthright Role Form

![JG IT Birthright Role Form](Screenshots/05_Phase3_JG_IT_Birthright_role_form.png)

The role creation form is open. Role type is set to Standard and the name JG_IT_Birthright is entered. Standard type means this role is assigned based on criteria rules rather than being manually requested. This is the correct type for birthright access because it fires automatically without human intervention.

---

### Step 6: Define Assignment Tab Open

![Define Assignment Tab](Screenshots/06_Phase3_JG_IT_Birthright_define_assignment_tab.png)

The Define Assignment tab is open showing the Standard Criteria option selected. This is where the automatic assignment rule gets built. The left sidebar shows the full role configuration menu including Configuration, Manage Access, Define Assignment, Access Requests, and Metadata Attributes. Define Assignment is where the intelligence lives.

---

### Step 7: Assignment Criteria Department Visible

![Assignment Criteria Department Visible](Screenshots/07_Phase3_assignment_criteria_department_visible.png)

The identity attribute dropdown is open showing Department visible in the list. This screenshot documents the navigation through the full attribute list to locate the department field. SailPoint ISC tracks a large number of identity attributes and knowing where to find the right one is part of the job.

---

### Step 8: Criteria Type Dropdown

![Criteria Type Dropdown](Screenshots/07_Phase3_JG_IT_Birthright_criteria_type_dropdown.png)

The Type dropdown is showing the three criteria options: Account Attribute, Entitlement, and Identity Attribute. Identity Attribute is the correct choice here because the department field lives on the core identity record itself, not on a connected account or entitlement. This distinction matters in production when attributes can come from multiple sources.

---

### Step 9: Assignment Criteria Complete

![Assignment Criteria Complete](Screenshots/08_Phase3_JG_IT_Birthright_assignment_criteria_complete.png)

The assignment criteria row is complete showing Identity Attribute, Department, Equals, IT. This rule means every identity in the tenant whose department attribute equals IT will automatically receive the JG_IT_Birthright role. No manual assignment needed. That is birthright access working exactly as designed.

---

### Step 10: Values Field Required Error

![Values Field Required Error](Screenshots/09_Phase3_JG_IT_Birthright_values_field_required_error.png)

On the first save attempt ISC threw a red validation error on the Values field saying This field is required even though IT was visibly typed in the box. The root cause is that this field requires the value to be confirmed as a tag by pressing Enter before the form will accept it. Typing text and pressing Enter converts it to a blue pill tag that the form recognizes as a valid submitted value.

---

### Step 11: Assignment Criteria Resolved

![Assignment Criteria Resolved](Screenshots/10_Phase3_JG_IT_Birthright_assignment_criteria_resolved.png)

After pressing Enter the IT value converted to a confirmed tag shown as a blue pill with an X next to it. The red validation error is gone and the Save button is active. This is the resolved state and a useful reference for anyone building assignment criteria in ISC for the first time.

---

### Step 12: JG IT Birthright Saved

![JG IT Birthright Saved Confirmed](Screenshots/11_Phase3_JG_IT_Birthright_saved_confirmed.png)

JG_IT_Birthright is saved and confirmed. The role exists in the tenant with its assignment criteria configured and ready to fire.

---

### Step 13: All Five Birthright Roles Complete

![All Five Birthright Roles Complete](Screenshots/12_Phase3_all_five_birthright_roles_complete.png)

All five department birthright roles are built and visible in the Roles list filtered by the JG prefix. Engineering, Finance, HR, IT, and Marketing birthright roles are all showing Standard type with their descriptions visible. This is the completed birthright access model covering all five departments.

---

### Step 14: All Seven Roles RBAC Model Complete

![All Seven Roles RBAC Model Complete](Screenshots/13_Phase3_all_seven_roles_RBAC_model_complete.png)

The complete RBAC model is built. Seven roles total. Five birthright roles covering all departments plus JG_Finance_Approver and JG_Finance_Requester as elevated Finance roles. These two elevated roles will become the two sides of the first SoD conflict pair in the next section. The design is intentional. Finance Approver and Finance Requester sitting next to each other in this list is not a coincidence. It is governance architecture.

---

## Section 3: Separation of Duties Policies

SoD stands for Separation of Duties. The concept comes from accounting and means no single person should control an entire process from start to finish without a second set of eyes. In IAM this means if someone can submit a payment request they should not also be the one who approves it. SailPoint ISC enforces this automatically by scanning identities against defined conflict pairs and flagging violations.

**Navigation note:** On this shared tenant the SoD policy builder is not accessible through the standard Admin navigation menu. It is found through Search in the top navigation bar by typing policies and selecting Policies from the results. This path was discovered through methodical investigation including checking the Admin mega menu, attempting direct URL navigation, consulting the SailPoint built in AI assistant, and searching entitlements. The Search navigation path is bookmarked and confirmed working.

---

### Step 15: Admin Navigation Menu Full

![Admin Navigation Menu Full](Screenshots/14_Phase3_admin_navigation_menu_full.png)

The full Admin navigation mega menu is visible showing all available sections. This screenshot documents the complete ISC admin structure including Dashboard, Identity Management, Access Model, Connections, Certifications, Password Management, Global, and Workflows columns. Understanding this menu layout is foundational to navigating the platform efficiently in production.

---

### Step 16: Marcus Access Tab Before Conflict

![Marcus Access Tab Before Conflict](Screenshots/15_Phase3_marcus_access_tab_before_conflict.png)

JG9005 Marcus Thompson is open on his Access tab showing one pre-existing shared tenant role called test role_1. Zero access profiles, zero entitlements, zero applications from my work. This is the clean before state for Marcus before the SoD conflict simulation is introduced.

---

### Step 17: Marcus Actions Menu No Role Assign

![Marcus Actions Menu No Role Assign](Screenshots/16_Phase3_marcus_actions_menu_no_role_assign.png)

The Actions dropdown on Marcus's identity page is showing Process Identity, Set User Levels, Delete Identity, Synchronize Attributes, Set Lifecycle State, Disable Identity, Reset Identity, and Reset Password. There is no Add Roles or Assign Roles option. Direct role assignment from the identity page is not available in this tenant configuration. This led to investigating alternative approaches including assigning through the role side and ultimately through the CSV source entitlement approach documented in the steps below.

---

### Step 18: SoD Policy Creation Found Via Search

![SoD Policy Creation Found Via Search](Screenshots/17_Phase3_SoD_policy_creation_found_via_search.png)

The SoD policy creation screen was found by navigating to Search in the top navigation bar and typing policies. Two options are visible on this screen: Separation of Duties Policy and General Policy. The description on the SoD card reads exactly: To create an SoD Policy, you will create two lists of access items. Any identity that has access found in one list cannot have access found in the other. That is the complete concept of Separation of Duties explained in one sentence. This screen is bookmarked at the URL shown in the address bar.

---

### Step 19: SoD Conflicting Access Lists Form

![SoD Conflicting Access Lists Form](Screenshots/18_Phase3_SoD_conflicting_access_lists_form.png)

The Separation of Duties Policy creation form is open showing two empty fields: Name your first conflicting access list and Name your second conflicting access list. The breadcrumb at the bottom shows the three step creation process: Conflicting Access, Select Access, Configuration. This is the starting point for building each conflict pair.

---

### Step 20: SoD Conflict Pair 1 Finance Named

![SoD Conflict Pair 1 Finance Named](Screenshots/19_Phase3_SoD_conflict_pair_1_finance_named.png)

The first conflict pair is named. Finance_Requester on the left and Finance_Approver on the right. No identity should hold access from both lists simultaneously. This pair enforces the business control that the person who submits a payment request cannot be the same person who approves it.

---

### Step 21: SoD Select Access Screen Empty

![SoD Select Access Screen Empty](Screenshots/20_Phase3_SoD_select_access_screen_empty.png)

The Select Access screen is open with both lists showing zero items. The Finance_Requester and Finance_Approver list headers are visible at the bottom of the screen ready to receive entitlements. This is the before state for the access selection step.

---

### Step 22: SoD Role Search Returns No Results

![SoD Role Search Returns No Results](Screenshots/21_Phase3_SoD_role_search_returns_no_results.png)

Searching for JG_Finance_Requester in the SoD access search returned no results. The root cause is that this search bar looks for entitlements, not roles. Roles and entitlements are different object types in ISC. The SoD policy engine operates at the entitlement level, not the role level. This discovery redirected the approach toward creating entitlements on the HR CSV source directly.

---

### Step 23: Finance Entitlements Shared Tenant

![Finance Entitlements Shared Tenant](Screenshots/21_Phase3_SoD_finance_entitlements_shared_tenant.png)

Searching for Finance in the SoD access search returned entitlements from other shared tenant users. Using shared tenant entitlements was deliberately avoided because those objects belong to other users and could be modified or deleted without notice. The correct approach is to build entitlements owned by my own source.

---

### Step 24: HR CSV Source Entitlement Management

![HR CSV Source Entitlement Management](Screenshots/22_Phase3_HR_CSV_source_entitlement_management.png)

The HR_Source_CSV_Lab source is open showing the full left sidebar with the Entitlement Management section visible. The source has six accounts all showing Enabled status. The next step is adding entitlements to this source by updating the CSV file with a groups column.

---

### Step 25: HR CSV Source Zero Entitlements

![HR CSV Source Zero Entitlements](Screenshots/23_Phase3_HR_CSV_source_zero_entitlements.png)

The Entitlements tab on the HR CSV source is showing zero entitlements. This is expected for a flat file delimited source that does not have a groups column in the CSV schema. The fix is to add a groups column to the CSV file, assign entitlement values to each identity, and run a new aggregation. SailPoint will discover the groups column and register the values as entitlements automatically.

---

### Step 26: HR CSV Source Before Upload

![HR CSV Source Before Upload](Screenshots/24_Phase3_HR_CSV_source_before_upload.png)

The HR CSV source accounts page is showing all six JG accounts before the updated CSV is uploaded. The Review and Import Accounts option is visible in the left sidebar. The source is configured to pull the CSV file via SFTP from the local SFTP server running on the Windows 11 machine serving the file from the same folder as the original CSV.

---

### Step 27: HR CSV Aggregation With Groups Column

![HR CSV Aggregation With Groups Column](Screenshots/25_Phase3_HR_CSV_aggregation_with_groups_column.png)

The updated CSV file with the groups column has been placed in the SFTP folder and an account aggregation was run. The aggregation scanned all six accounts successfully. The groups column added to the CSV assigns the following entitlements by design: JG9001 James Carter receives IT_Admin, JG9002 Maria Santos receives Finance_Requester, JG9003 Derek Williams receives IT_Auditor, JG9005 Marcus Thompson receives Finance_Approver, and JG9006 Emily Johnson receives HR_DataEntry. JG9004 Sarah Mitchell is terminated and receives no entitlement.

---

### Step 28: Entitlements Discovered After Aggregation

![Entitlements Discovered After Aggregation](Screenshots/26_Phase3_entitlements_discovered_after_aggregation.png)

All five entitlements are now visible in the HR CSV source. Finance_Approver, Finance_Requester, HR_DataEntry, IT_Admin, and IT_Auditor are all showing as group type entitlements sourced from HR_Source_CSV_Lab. Zero entitlements became five entitlements through a deliberate CSV schema update and reaggregation. These are now available to attach to SoD policies.

---

### Step 29: SoD Conflict Pair 1 Configuration

![SoD Conflict Pair 1 Configuration](Screenshots/27_Phase3_SoD_conflict_pair_1_configuration.png)

The Configuration step for the first SoD policy is showing the policy name JG_SoD_Finance_RequestApprove and the full description: No identity should hold both Finance Requester and Finance Approver access simultaneously. Prevents self-approval of financial transactions. SOX control.

---

### Step 30: SoD Conflict Pair 1 Review Summary

![SoD Conflict Pair 1 Review Summary](Screenshots/27_Phase3_SoD_conflict_pair_1_review_summary.png)

The complete policy review summary is visible before saving. Policy name, description, policy implementation showing Finance_Requester with 1 item and Finance_Approver with 1 item, policy owner set to vijay, violation owner set to Manager, mitigating controls documented, and correction advice documented. Every field is filled. This is what a production ready SoD policy looks like before activation.

---

### Step 31: SoD Conflict Pair 1 Policy Owners

![SoD Conflict Pair 1 Policy Owners](Screenshots/28_Phase3_SoD_conflict_pair_1_policy_owners.png)

The policy owners configuration step is showing Policy Owner set to Individual with vijay selected and Violation Owner set to Manager. Setting the violation owner to Manager means that when a violation is detected the review and remediation task routes to the manager of the identity that triggered it. This reflects how violation workflows operate in real enterprise governance programs.

---

### Step 32: SoD Conflict Pair 1 Saved Confirmed

![SoD Conflict Pair 1 Saved Confirmed](Screenshots/28_Phase3_SoD_conflict_pair_1_saved_confirmed.png)

The first SoD policy JG_SoD_Finance_RequestApprove is saved and confirmed. The toast notification at the bottom of the screen confirms creation and the policy is visible in the list showing Separation of Duties type and Enforced status. This is the end state for Conflict Pair 1.

---

### Step 33: All Five SoD Policies Complete

![All Five SoD Policies Complete](Screenshots/29_Phase3_all_five_SoD_policies_complete.png)

All five JG SoD policies are live in the policy list. Every policy shows Separation of Duties type, Enforced status, and was modified on May 13 2026. The five conflict pairs built are:

**JG_SoD_Finance_RequestApprove:** No identity should hold both Finance Requester and Finance Approver. Prevents self-approval of financial transactions. SOX control.

**JG_SoD_HR_DataEntry_FinanceApprove:** No identity should hold both HR data entry and Finance approval access. Prevents unauthorized payroll manipulation.

**JG_SoD_HR_DataEntry_ITAdmin:** No identity should hold both HR data entry and IT Admin access. Prevents modification of HR records alongside system level access.

**JG_SoD_IT_Admin_FinanceApprove:** No identity should hold both IT Admin and Finance Approver access. Prevents privileged users from approving their own financial transactions.

**JG_SoD_IT_AdminAuditor:** No identity should hold both IT Admin and IT Auditor access. Prevents tampering with audit logs after making system changes.

---

### Step 34: SoD Conflict Pair 1 Violation Guidance

![SoD Conflict Pair 1 Violation Guidance](Screenshots/29_Phase3_SoD_conflict_pair_1_violation_guidance.png)

The Addressing Violations configuration step is showing the Mitigating Controls and Correction Advice fields filled in for the Finance conflict pair. Mitigating Controls states that Finance payment transactions are reviewed monthly by the Finance Director with dual approval required for transactions exceeding ten thousand dollars. Correction Advice states that either the Finance Requester or Finance Approver entitlement must be removed from the identity immediately with escalation to the Finance Director and IAM team within 24 hours.

---

## Section 4: Access Certification Campaign

An access certification campaign is a formal review process where a designated reviewer looks at every active identity and their current access and makes a documented decision to either certify that the access is appropriate or revoke it. In SOX compliant environments these campaigns run at minimum annually and the decisions are retained as audit evidence.

**Why a Source Owner Campaign was used instead of a Manager Campaign:** The initial campaign was built as a Manager Campaign which routes review tasks to the manager of each identity. Because the HR CSV source does not have a manager attribute populated the Manager Campaign could not route any tasks to a reviewer for the JG identities. The Manager Campaign is documented as a real world example of what happens when identity data is incomplete. A Source Owner Campaign was created as the solution, scoping the review directly to the HR_Source_CSV_Lab source and routing all tasks to vijay as the source owner.

---

### Step 35: Certification Campaigns Before Creation

![Certification Campaigns Before Creation](Screenshots/30_Phase3_certification_campaigns_before_creation.png)

The Certification Campaigns page is showing six existing campaigns from other shared tenant users. None are mine. This is the before state for the certification section.

---

### Step 36: Certification Campaign Form Complete

![Certification Campaign Form Complete](Screenshots/32_Phase3_certification_campaign_form_complete.png)

The Manager Campaign creation form is fully filled out showing campaign name JG_2026_Q2_Access_Review, description, deadline of May 27 2026, campaign filter set to Exclude Uncorrelated Identities, email notifications disabled, undecided access items set to Maintain, and comments required for revoke decisions only. Every setting has a governance reason behind it.

---

### Step 37: Certification Campaign Preview Ready

![Certification Campaign Preview Ready](Screenshots/33_Phase3_certification_campaign_preview_ready.png)

The Manager Campaign is showing Preview Ready status with 112 reviewers remaining. The large reviewer count is because a Manager Campaign on a shared tenant picks up all identities that have a manager attribute populated across the entire tenant population. This confirmed the need for a differently scoped campaign to target only the JG identities.

---

### Step 38: Certification Campaign Preview Reviewers

![Certification Campaign Preview Reviewers](Screenshots/34_Phase3_certification_campaign_preview_reviewers.png)

The campaign preview is showing 112 reviewers all in Not Started status. This screenshot documents the scale mismatch between a shared tenant Manager Campaign and the targeted governance work needed for this portfolio. The Start Campaign button is visible at the top right.

---

### Step 39: Certification Campaign Active

![Certification Campaign Active](Screenshots/35_Phase3_certification_campaign_active.png)

The Manager Campaign JG_2026_Q2_Access_Review is now showing Active status in the campaign list. This campaign is live and serves as documentation of the Manager Campaign type and its behavior on a shared tenant with incomplete manager attribute data.

---

### Step 40: Certification Review Queue Active

![Certification Review Queue Active](Screenshots/36_Phase3_certification_review_queue_active.png)

The reviewer facing Certifications page is showing three JG_2026_Q2_Access_Review cards. These tasks were reassigned from other shared tenant users to the vijay account. Each card shows 0 of 2 decisions made and 12 days remaining. The JG identities are not in these task batches because they have no manager attribute mapped.

---

### Step 41: Certification Review Task Details

![Certification Review Task Details](Screenshots/37_Phase3_certification_review_task_details.png)

A review task detail panel is open showing the full campaign metadata. The description is visible confirming this is the JG quarterly access certification campaign. Decisions are at 0 percent complete with 2 remaining. The reviewer and certification owner are both vijay. The Continue button routes into the review queue.

---

### Step 42: Certification Review Queue Open

![Certification Review Queue Open](Screenshots/38_Phase3_certification_review_queue_open.png)

The review queue is open showing testuser5 with acct_pay and read entitlements from shared tenant sources. These are not JG identities. This screenshot documents the finding that the Manager Campaign routed shared tenant user tasks to the vijay account rather than the JG identity tasks, confirming the manager attribute gap as the root cause.

---

### Step 43: Source Owner Campaign Form Complete

![Source Owner Campaign Form Complete](Screenshots/39_Phase3_source_owner_campaign_form_complete.png)

The Source Owner Campaign creation form is filled out showing the new campaign name JG_2026_Q2_Source_Owner_Review, updated description noting this supplements the manager campaign with direct source owner governance, email notifications disabled, and comments required for revoke decisions only. Source Owner Campaign type routes review tasks to the owner of the source that identities belong to, bypassing the manager attribute requirement entirely.

---

### Step 44: Source Owner Campaign HR CSV Selected

![Source Owner Campaign HR CSV Selected](Screenshots/40_Phase3_source_owner_campaign_HR_CSV_selected.png)

HR_Source_CSV_Lab is selected as the source scope for the campaign showing vijay as the owner. This is the critical configuration step that scopes the campaign exclusively to the six JG identities. By targeting only this source the campaign produces a clean review queue containing only the identities built for this governance lab. This is the fix to the 112 reviewer problem.

---

### Step 45: Source Owner Campaign Preview Ready

![Source Owner Campaign Preview Ready](Screenshots/41_Phase3_source_owner_campaign_preview_ready.png)

The Source Owner Campaign is showing Preview Ready with 1 reviewer remaining. Compare this to the Manager Campaign showing 112 reviewers in the same list. The Source Owner Campaign is scoped correctly. One reviewer, vijay, reviewing all identities from the HR_Source_CSV_Lab source.

---

### Step 46: Both Campaigns Active

![Both Campaigns Active](Screenshots/42_Phase3_both_campaigns_active.png)

Both JG campaigns are now showing Active status at the top of the campaign list. The Manager Campaign JG_2026_Q2_Access_Review shows 112 reviewers and Manager type. The Source Owner Campaign JG_2026_Q2_Source_Owner_Review shows 1 reviewer and Source Owner type. Running both campaigns simultaneously demonstrates knowledge of campaign types and scoping strategy, not just campaign creation.

---

### Step 47: Source Owner Review Queue Ready

![Source Owner Review Queue Ready](Screenshots/43_Phase3_source_owner_review_queue_ready.png)

The Source Owner Campaign card in the reviewer facing Certifications page is showing JG_2026_Q2_Source_Owner_Review with 0 of 5 decisions made and 14 days remaining. Five decisions means five identities in scope, which matches the five active JG identities from the HR CSV source.

---

### Step 48: JG Identities in Review Queue

![JG Identities in Review Queue](Screenshots/44_Phase3_JG_identities_in_review_queue.png)

The review queue is open and all five JG identities are visible in the left sidebar: JG9001, JG9002, JG9003, JG9005, and JG9006. JG9001 James Carter is currently selected showing his IT_Admin entitlement from HR_Source_CSV_Lab with certify and revoke decision buttons visible. This is the governance review interface working exactly as designed with the correct identities in scope.

---

### Step 49: JG9002 Finance Requester Review

![JG9002 Finance Requester Review](Screenshots/45_Phase3_JG9002_finance_requester_review.png)

JG9002 Maria Santos is open showing her Finance_Requester entitlement from HR_Source_CSV_Lab. Maria is a Financial Analyst in the Finance department. Finance_Requester is the correct entitlement for her role. This access was certified.

---

### Step 50: JG9003 Review Queue Current State

![JG9003 Review Queue Current State](Screenshots/46_Phase3_JG9003_review_queue_current_state.png)

JG9003 Derek Williams is open in the review queue. Derek is a Systems Administrator in IT. He holds IT_Auditor rather than IT_Admin as a deliberate governance design decision. Separating IT_Admin on JG9001 James Carter from IT_Auditor on JG9003 Derek Williams demonstrates the JG_SoD_IT_AdminAuditor conflict pair. In production this separation prevents a systems administrator from auditing their own changes. This access was certified.

---

### Step 51: JG9005 Finance Approver SoD Conflict Identified

![JG9005 Finance Approver SoD Conflict Identified](Screenshots/47_Phase3_JG9005_finance_approver_SoD_conflict_identified.png)

JG9005 Marcus Thompson is open showing Finance_Approver from HR_Source_CSV_Lab. This is the SoD conflict scenario. Marcus holds Finance_Approver. Maria Santos JG9002 holds Finance_Requester. Per policy JG_SoD_Finance_RequestApprove no single identity should hold both entitlements simultaneously. Marcus does not hold both but the combination across the two identities without SoD controls would allow a coordinated bypass of the payment approval process. This access is flagged for revocation as part of the governance review remediation.

---

### Step 52: JG9005 Finance Approver Revocation Comment

![JG9005 Finance Approver Revocation Comment](Screenshots/48_Phase3_JG9005_finance_approver_revocation_comment.png)

The Revoke panel is open for Finance_Approver on JG9005. The comment field is filled with the full remediation justification: SoD conflict identified. Finance_Approver conflicts with Finance_Requester held by JG9002 Maria Santos per policy JG_SoD_Finance_RequestApprove. Access revoked per SOX compliance review. The Require Comments for Revoke Decisions Only setting configured during campaign creation is working correctly by requiring this justification before the revocation can be submitted.

---

### Step 53: JG9005 Revocation Confirmed JG9006 Next

![JG9005 Revocation Confirmed JG9006 Next](Screenshots/49_Phase3_JG9005_revocation_confirmed_JG9006_next.png)

The success toast at the top of the screen confirms all decisions have been made for JG9005. ISC automatically advanced to JG9006 Emily Johnson who is showing HR_DataEntry from HR_Source_CSV_Lab. Emily is an HR Specialist. HR_DataEntry is the correct entitlement for her role. This access was certified.

---

### Step 54: All Five Identities Decisions Complete

![All Five Identities Decisions Complete](Screenshots/50_Phase3_all_five_identities_decisions_complete.png)

Every identity in the review queue is showing a green checkmark. JG9001, JG9002, JG9003, JG9005, and JG9006 all confirmed. The screen is showing One more step with the Finish button ready. Five identities reviewed, five decisions documented, one SoD conflict remediated. The counter at the bottom shows 1 to 5 of 5 identities. This is the complete governance review record before sign off.

---

### Step 55: Certification Campaign Completed

![Certification Campaign Completed](Screenshots/51_Phase3_certification_campaign_completed.png)

The campaign completion toast confirms: Success! JG_2026_Q2_Source_Owner_Review has been completed. All five JG identities are showing green checkmarks in the sidebar. The campaign is signed off and the decisions are finalized. The Finance_Approver revocation on JG9005 is now a permanent record in the campaign history.

---

## Section 5: SOX Audit Evidence

SOX compliance requires documented evidence that access reviews were conducted, decisions were made by authorized reviewers, and any flagged access was remediated. SailPoint ISC generates this evidence automatically at campaign completion. The reports below are the actual exports from the completed JG_2026_Q2_Source_Owner_Review campaign.

---

### Step 56: Certification Campaign Completed List

![Certification Campaign Completed List](Screenshots/52_Phase3_certification_campaign_completed_list.png)

The Completed campaigns tab is showing JG_2026_Q2_Source_Owner_Review at the top of the list with Complete status, created May 14 2026, due May 28 2026, zero reviewers remaining, and Source Owner type. This is the completed campaign record.

---

### Step 57: SOX Audit Reports Available

![SOX Audit Reports Available](Screenshots/53_Phase3_SOX_audit_reports_available.png)

The Download Campaign Reports panel is open showing four available reports all generated six minutes after campaign completion. Campaign Status Report, Certification Signoff Report, Campaign Composition Report, and Campaign Remediation Status Report are all available for download. Each report serves a specific audit purpose.

---

### Step 58: PDF Download Auth Prompt

![PDF Download Auth Prompt](Screenshots/54_Phase3_PDF_download_auth_prompt.png)

Attempting to download reports in PDF format triggered a browser authentication prompt from the SailPoint API endpoint. On this shared demo tenant the PDF generation routes through a separate API call that requires credentials not available through the browser interface. PDF downloads were not completed. All four reports were downloaded in CSV format which contains the same underlying data in a format that auditors can load directly into Excel for analysis.

---

### Step 59: SOX Evidence Files Downloaded

![SOX Evidence Files Downloaded](Screenshots/55_Phase3_SOX_evidence_files_downloaded.png)

Four CSV audit report files are saved in the JG_Phase3_Evidence folder located at WORK G: > HomeLab > sailpoint-governance-program > JG_Phase3_Evidence. All files are timestamped May 14 2026 and named with the JG_2026_Q2_Source_Owner_Review prefix. These files are included in the Evidence directory of this repository.

The four exported reports are:

**Campaign Status Report:** Overall campaign completion metrics showing who reviewed what access and when decisions were made.

**Certification Signoff Report:** The primary SOX artifact documenting that a designated reviewer formally signed off on all access decisions within the campaign scope.

**Campaign Composition Report:** Documents what was in scope for the review including which identities and entitlements were evaluated.

**Campaign Remediation Status Report:** Documents which access items were revoked and the remediation actions taken. This report contains the Finance_Approver revocation record for JG9005 Marcus Thompson including the full SoD justification comment.

---

## Phase 3 Summary

This project built a complete enterprise governance program inside SailPoint ISC from scratch using a shared demo tenant and a locally hosted CSV source.

**RBAC Model:** Seven roles built with automated department based assignment criteria covering Engineering, Finance, HR, IT, and Marketing departments plus two elevated Finance roles designed to support SoD conflict detection.

**Separation of Duties:** Five SoD conflict pairs built with full policy configuration including business justification, mitigating controls, correction advice, and violation routing to managers. SoD policy builder was located through the Search navigation after methodical investigation confirmed it is not accessible through the standard Admin menu on this tenant configuration.

**Access Certification:** Two campaigns built demonstrating both Manager Campaign and Source Owner Campaign types. The Manager Campaign documented the real world impact of missing manager attributes on campaign scoping. The Source Owner Campaign successfully reviewed all five active JG identities with one SoD conflict remediation documented and signed off.

**SOX Audit Evidence:** Four CSV report exports from the completed campaign are stored in the Evidence directory of this repository representing real exportable audit artifacts from a live SailPoint ISC governance review.

---

*Built by Justin Gallimore | IAM Engineer Portfolio | Phase 3 of 3*
