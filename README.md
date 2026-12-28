# Secure Identity Lifecycle Lab

**Microsoft Entra ID | SC-300 aligned | Work in progress**

A joiner, mover and leaver lab with fictional identities in a test tenant.

## Architecture and status

Verified: disabled lab employee → assigned security group. A non-gallery test app was created separately; no app assignment or SSO was configured by us.

Planned: group-based app access → access controls → review and offboarding. No authentication, app access or governance test has been completed.

## Build log and verification

On 28 December 2026, an assigned security group and fictional member account were created. The group member list later showed one member, SC300 Lab Employee 01.

The user overview showed Disabled, one group, and zero applications, roles and licenses. The portal reported SC300-Lab-Test-App added successfully; its assignment and configuration read-back remains pending.

## Evidence

These cropped notifications show portal responses, not independent proof of the full configuration.

![Member added notification](sc300-member-added.png)

![Test app created notification](sc300-app-created.png)

Credentials, tenant identifiers and real user details are excluded.

Reference: https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-300
