# Bug Report: Unsubscribe Endpoint IDOR

## Summary

Changing a mail ID in an unauthenticated unsubscribe endpoint can expose victim data and unsubscribe users without permission.

## Vulnerability Type

IDOR / Privacy Leak / Unauthorized Action

## Severity

High

## Related CWE

CWE-639: Authorization Bypass Through User-Controlled Key

## Steps to Reproduce

1. Send a request to a mock unsubscribe endpoint with a mail ID.
2. Change the mail ID.
3. Observe that another user's email/account data is returned.
4. Observe that an unsubscribe action is performed.

## Expected Behavior

Unsubscribe links should use signed, scoped, short-lived tokens and avoid exposing unnecessary account data.

## Actual Behavior

The endpoint trusts a user-controlled mail ID and returns sensitive fields without authentication.

## Impact

- Victim email addresses and account IDs may leak.
- Users can be unsubscribed without consent.
- Mass automation can damage trust and communication reliability.

## Remediation

- Use signed unsubscribe tokens instead of raw IDs.
- Do not return email/account UUIDs in unsubscribe responses.
- Rate-limit and monitor unsubscribe abuse.

## Evidence Guidance

For a real responsible disclosure report, include only authorized evidence:

- Redacted screenshots
- Redacted request and response examples
- Timeline of testing
- Clear reproduction steps
- No real secrets, tokens, private personal data, or destructive live actions

## CTF Lab

The lab in `labs/ctf-game` teaches this bug class using safe mock data. Complete all missions to reveal the flag.
