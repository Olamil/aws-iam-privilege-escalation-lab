# AWS IAM Privilege Escalation & Remediation

## Objective
Understand how excessive identity permissions can allow a test user to change its own access and verify remediation.

## Environment
AWS IAM, AWS CLI and Kali Linux VM in a controlled lab account.

## Work completed
- Created a test IAM user with an intentionally over-permissive custom policy.
- Verified the lab identity and initially attached permissions.
- Demonstrated that the user could attach the AWS-managed ReadOnlyAccess policy to itself.
- Removed the excessive permissions through the AWS console and repeated the test.

## Results
Before remediation, the policy attachment succeeded. After remediation, AWS returned AccessDenied for the same action.

## Limitations
This demonstrated self-attachment of ReadOnlyAccess, not obtaining administrator privileges. Removing both policies also removed existing permissions; a production least-privilege policy would need to retain the minimum permissions required for the user's duties.

## Lessons learned
Review permissions that let identities change their own effective access, not only the permissions they already hold. Validate remediation with a repeat test.

## Evidence and scope
Report-based controlled lab. Redacted evidence is pending publication. No access keys, AWS account identifiers, private report links or live credentials are included.
