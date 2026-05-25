# Lessons Learned

## sailpoint-governance-program

This document covers what broke during the build, what caused it, how it was fixed, and what the production equivalent would look like. These are not hypothetical scenarios. Every issue here happened in a live SailPoint ISC shared tenant environment and required real investigation to resolve.

---

## Issue 01: SoD Policy Builder Not Accessible Through Standard Navigation

**What broke:**

The Separation of Duties policy builder could not be located through the standard Admin navigation menu. The expected path through the Admin mega menu did not surface the SoD policy configuration. Direct URL navigation attempts did not resolve to the correct page. The feature appeared to not exist or not be available in the tenant.

**Root cause:**

On the shared SailPoint ISC tenant the SoD policy builder is not exposed through the standard Admin navigation hierarchy. The navigation structure in a shared tenant differs from a dedicated tenant where all menu items are visible to the admin. The feature exists and is accessible but requires a non-obvious navigation path that is not documented in the standard SailPoint admin UI walkthrough.

**How it was fixed:**

The correct path was discovered through methodical investigation across four separate approaches:

1. The Admin mega menu was checked in full — SoD policy was not present
2. Direct URL navigation was attempted using known SailPoint ISC URL patterns — did not resolve
3. The SailPoint built-in AI assistant was queried for the navigation path — confirmed the feature exists but did not surface the exact path
4. The Entitlements section was checked as a potential alternate location — not found there

The working path was found by using the Search bar in the top navigation and typing policies. Selecting Policies from the search results navigated directly to the policy builder. This path is confirmed working and bookmarked.

**What production looks like:**

In a production dedicated SailPoint ISC tenant the SoD policy builder is accessible through Admin > Identities > Policies or through the Governance module depending on the tenant configuration and the navigation template applied by the SailPoint administrator. Shared tenants used for training and certification labs frequently have restricted or restructured navigation compared to dedicated tenant deployments. Knowing how to navigate around these differences — using search, direct URLs, and platform AI tools — is a practical skill that applies directly to production environments where navigation can vary across tenant configurations and ISC release versions.

---

## Issue 02: Access Certification Campaign Reviewer Assignment

**What broke:**

During access certification campaign configuration the reviewer assignment logic required careful planning. Assigning the wrong reviewer type or leaving reviewer assignment unconfigured causes the campaign to either route reviews to incorrect stakeholders or fail to generate review tasks entirely.

**Root cause:**

SailPoint ISC supports multiple reviewer assignment patterns — manager review, owner review, entitlement owner review, and static reviewer assignment. In a lab environment with synthetic identities the manager attribute on test identities is either unpopulated or points to another synthetic identity. Campaigns configured to route to the manager reviewer type produce no actionable review tasks when the manager attribute is empty.

**How it was fixed:**

The campaign was configured with a static reviewer assignment mapped to the lab admin identity to ensure review tasks generated and were completable in the lab context. The campaign fired correctly and produced review items that could be actioned and documented.

**What production looks like:**

In production reviewer assignment is driven by the identity governance design — typically manager review for birthright access and entitlement owner review for application-specific access. The manager attribute is populated and maintained by the HR system integration through the Joiner-Mover-Leaver pipeline. Empty manager attributes in production are treated as a data quality issue that feeds back to the HR system owner for remediation. Access reviews with no assigned reviewer are a compliance gap that would appear as a finding in a SOX or SOC 2 audit.

---

## What I Would Do Differently in Production

The SoD policy builder navigation path would be documented in the team runbook immediately upon discovery. Navigation quirks in shared or configured tenants are easy to forget and rediscovering them costs time every time a new team member onboards.

Identity attribute completeness — particularly manager, department, and email — would be validated as part of the joiner provisioning acceptance criteria before any governance campaigns are configured against those identities. Campaigns built on incomplete identity data produce incomplete results.

SoD policies would be designed in collaboration with the compliance or audit team before being built in the platform. The policy logic needs to reflect actual regulatory requirements, not assumptions about what constitutes a conflict. Building first and validating with compliance later is a common mistake that results in rework.

---

*Built by Justin Gallimore | [github.com/JustinGallimore](https://github.com/JustinGallimore)*
