# Secure Identity Lifecycle Lab

**Microsoft Entra ID | SC-300 aligned | Work in progress**

This lab models a joiner, mover and leaver lifecycle using fictional identities in a test tenant. The goal is to build and verify least-privilege access step by step.

## Architecture and scope

Current: fictional disabled employee -> assigned employee security group. Planned: group-based access to a test app -> access controls -> review and offboarding. The group is not a privileged role; no app or role access was selected at creation.

## Build log

On 28 December 2026, the lab security group was created with assigned membership and initially no members or owners. A fictional member account was created with sign-in disabled and no assignments selected. The portal reported that the member was added to the group; the list still showed zero after refresh, so independent read-back remains pending.

## Verification and next steps

Pending: read back the account state and membership; test a least-privilege app assignment; evaluate MFA and Conditional Access in a lab scope where licensed; review access and demonstrate offboarding and audit evidence. No authentication, app access or governance test has been claimed as complete.

## Evidence and references

Sanitized screenshots are pending review. Credentials, tenant identifiers and real user details are excluded. Reference: https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-300
