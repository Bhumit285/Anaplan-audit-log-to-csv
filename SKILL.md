---
name: anaplan-audit-log-to-csv
description: Convert an Anaplan audit export (.cef) into a CSV with User ID, First Name, Last Name and User Email by looking users up in Anaplan Administration.
---

# Anaplan audit log to CSV

Use when the user gives an Anaplan audit report (.cef, e.g. "Anaplan Audit Report Last 30 days") and wants a CSV with user identity columns (User ID, First Name, Last Name, User Email).

## Why a lookup is needed
The .cef file has only `userId=<32-char hex>`. Names and emails are not in it. The Anaplan MCP connector reads model data only and cannot list tenant users, so names and emails come from Anaplan Administration in a browser. Read-only: never change anything in Anaplan.

## Steps
1. Copy the .cef to the working directory (uploads are read-only). Get unique user IDs: `grep -o 'userId=[0-9a-zA-Z_]*' file.cef | sort | uniq -c | sort -rn`. IDs starting with `INTERNAL_` are system/service accounts: do not look them up; give them blank names and email `System/Internal`.
2. Use the browser the user prefers (Claude in Chrome if requested; load its skill first). The user must already be signed in; never type their password, ask them to sign in and wait.
3. For each 32-hex ID open `https://us1a.app.anaplan.com/administration/users/<userId>` (use the tenant's region host), wait ~3 seconds, then zoom on the right-hand details panel (about region x 1180-1565, y 40-520). get_page_text and JS cannot read this panel, so read Name and Email address from the zoomed screenshot, and confirm the User ID shown matches the ID requested. Do one ID at a time in the same tab.
4. Save the mapping to a small `users.csv` with columns `user_id,email,first_name,last_name` (first name = first word of Name, last name = the rest; keep service accounts as is). Keep emails in this data file, not hard-coded in the script. Emails may not follow first.last; copy exactly what the panel shows.
5. Parse each CEF line with a script that reads users.csv. The timestamp precedes `  CEF:0|`. Split the remainder on `|`: index 3 = event code, 4 = event name (can be EMPTY, e.g. DO-01, so do not use a fixed-count split), 5 onward = extension (rejoin with `|`). Extract key=value fields by regex: userId, success, objectId, ipAddress, id; additionalAttributes is a JSON object followed by another key; userAgent runs up to ` checksum=` (unescape `\/`).
6. Write the CSV as utf-8-sig with columns: Timestamp (UTC), Event Code, Event Name, User ID, First Name, Last Name, User Email, Success, Object ID, Additional Attributes, IP Address, User Agent, Event ID.
7. Verify: row count equals non-empty .cef line count; every non-INTERNAL ID has a name and email; per-user row counts match the counts from step 1.
8. Deliver the CSV and state: which IDs were system accounts, that names/emails were read from screenshots (ask the user to spot-check unusual spellings), and that nothing in Anaplan was changed.

## Gotchas
- Some events (e.g. DO-01) have an empty event name, which breaks naive `split('|', 6)` indexing.
- A large share of events in a typical export belong to `INTERNAL_19000000000` (integration runs).
- The Anaplan MCP user-listing tools and the Users system list are not available through the connector.
