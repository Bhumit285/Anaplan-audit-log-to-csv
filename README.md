# Anaplan audit log to CSV

A Claude skill that turns an Anaplan audit export (`.cef`) into a CSV with User ID, First Name, Last Name and User Email columns.

Install: copy `skills/anaplan-audit-log-to-csv/` into your Claude skills folder, or upload `SKILL.md` as a custom skill.

Notes: the skill looks users up in Anaplan Administration through a browser where you are already signed in. It is read-only and contains no user data.
