# Unsubscribe Endpoint IDOR - CTF Lab Guide

This lab is a realistic mock simulation for one bug class.

## Goal

Find the bug in the mock app and unlock the flag.

## How to Run

From this repo root:

```bash
python -m http.server 8000
```

Open:

```text
http://localhost:8000/labs/ctf-game/
```

## What to Do

1. Send the unsubscribe request with the default mail ID.
2. Change the mail ID to the victim value shown in the lab.
3. Send the request again.
4. The response leaks victim data and the flag unlocks.

## What You Should Learn

Public unsubscribe flows still need protection. A valid link should prove permission without exposing raw internal objects.

## Safety

This is a local mock app. Do not repeat these actions against real websites unless you have explicit authorization.
