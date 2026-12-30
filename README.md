# Secure Identity Lifecycle Lab

**Microsoft Entra ID | SC-300 aligned | Work in progress**

A joiner, mover and leaver lab with fictional identities in a test tenant.

## Architecture and status

Verified: disabled lab employee → assigned security group. A non-gallery test app was created separately; no app assignment or SSO was configured by us.

Planned: group-based app access → access controls → review and offboarding. No authentication, app access or governance test has been completed.

## Build log and verification

On 28 December 2026, an assigned security group and fictional member account were created. The group member list later showed one member, SC300 Lab Employee 01.

The user overview showed Disabled, one group, and zero applications, roles and licenses. The portal reported SC300-Lab-Test-App added successfully; its assignment and configuration read-back remains pending.

## Access verification plan

**Can this employee use the app?** The current evidence establishes group membership. The account is disabled, so a failed sign-in alone cannot tell us whether the app enforces group assignment.

The checks below are planned. Use fictional, non-admin accounts in the test tenant and record each outcome separately.

| Check | Expected result | Evidence to keep | Status |
| --- | --- | --- | --- |
| Configuration | The app requires assignment. The intended group has the expected app role. | App properties and the assignment list, including any direct grants | Pending |
| Joiner | An enabled direct member reaches the test app with the intended role. | Fresh sign-in result and the role visible inside the app | Pending |
| Negative control | An otherwise equivalent, enabled nonmember with no other grant is denied for lack of assignment. | Denial reason and a check for alternate assignments | Pending |
| Mover | After a role change, the new role works and the previous permission is gone. | Before and after assignments plus both app-level checks | Pending |
| Leaver | A disabled user cannot start a new session. Check earlier sessions separately. | New sign-in result, status of an existing session and UTC observation times | Pending |

### How to interpret the results

- Group-based application assignment requires Microsoft Entra ID P1 or P2. If the feature is unavailable, mark the group test **blocked**. A direct user assignment tests a different path.
- For each access check, use a fresh session and record the reason for a denial. A failed MFA challenge leaves the assignment question open.
- If the application cannot complete sign-in yet, keep the app-level result **pending**. An assignment screenshot documents configuration only.
- Record the test alias, UTC time, expected result, observed result and a redacted evidence link. Exclude real identities, tenant IDs, session cookies and tokens.

[Microsoft Learn on app assignment](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/assign-user-or-group-access-portal) · [How existing sessions affect access revocation](https://learn.microsoft.com/en-us/entra/identity/users/users-revoke-access)

## Evidence

These cropped notifications show portal responses, not independent proof of the full configuration.

![Member added notification](sc300-member-added.png)

![Test app created notification](sc300-app-created.png)

Credentials, tenant identifiers and real user details are excluded.

Reference: https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-300
