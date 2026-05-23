# Remediation Notes

## Main Fixes

- Use signed unsubscribe tokens instead of raw IDs.
- Do not return email/account UUIDs in unsubscribe responses.
- Rate-limit and monitor unsubscribe abuse.

## Engineering Checklist

- Add server-side authorization checks.
- Add regression tests for the reported scenario.
- Log suspicious repeated attempts.
- Return minimal response data.
- Document intended business rules.
- Review related endpoints for the same pattern.

## Verification

After remediation, confirm:

- The old step no longer reproduces: Send a request to a mock unsubscribe endpoint with a mail ID.
- The old step no longer reproduces: Change the mail ID.
- The old step no longer reproduces: Observe that another user's email/account data is returned.
- The old step no longer reproduces: Observe that an unsubscribe action is performed.
