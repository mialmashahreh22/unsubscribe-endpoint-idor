# Unsubscribe Endpoint IDOR - Bug Explanation

## What Is the Bug?

Changing the mail ID in an unsubscribe endpoint lets an anonymous user unsubscribe another person and see private account data.

## Vulnerability Type

IDOR / Privacy Leak / Unauthorized Action

## Why It Happens

The endpoint uses a raw object ID instead of a signed, scoped unsubscribe token. It also returns more user data than necessary.

## Why It Matters

Public unsubscribe flows still need protection. A valid link should prove permission without exposing raw internal objects.

## Safe Lab Version

This repository includes a safe local simulation of the bug. The lab does not contact any real target or live service.

Lab path:

```text
labs/ctf-game/
```

## How to Fix

- Use signed, short-lived unsubscribe tokens.
- Do not return email addresses or account UUIDs in the response.
- Rate-limit and monitor unsubscribe requests.

## Responsible Disclosure Note

For a real report, keep evidence redacted, avoid publishing secrets or private user data, and test only systems where you have permission.
