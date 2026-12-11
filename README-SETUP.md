# Daurah attendance — GitHub Pages + Google Apps Script

READY-TO-CONFIGURE PACKAGE. Not deployed, not live-tested. Participant UI is Malay.

## 1. Keep private data private
Only upload the contents of `github-public` to GitHub. NEVER upload `private-setup`, the original registration CSV, IC prefixes, session code list or spreadsheet ID. The API URL in config.js is intentionally public. Keep the spreadsheet sharing restricted.

The private CSV contains 65 supplied participants and 3 synthetic TEST participants. Only the FIRST FOUR IC digits are retained; full IC numbers are not included. Prefixes retain leading zeroes.

## 2. Google Sheet and Apps Script
1. Create a blank PRIVATE Google Sheet. Extensions > Apps Script.
2. Paste private-setup/Code.gs into Code.gs and save.
3. Run setup once and authorize access. It creates Participants, Sessions, Attendance and stores the Sheet ID in Script Properties.
4. In Participants: import participants-private.csv using File > Import > Upload > Replace current sheet. Do NOT replace the entire spreadsheet. Ensure the sheet tab is still named Participants. UNCHECK “Convert text to numbers, dates, and formulas”. Column C (IC4) must remain plain text, including leading zeroes.
5. In Sessions: similarly import sessions-private.csv, replacing this sheet ONLY. UNCHECK conversion. Keep the tab named Sessions. Codes must remain four-character text. OpensAt/ClosesAt must stay ISO-8601 text with +08:00 offsets as supplied.
6. Deploy > New deployment > Web app > Execute as: Me > Who has access: Anyone. Authorize and copy the URL ending /exec. Anyone access may be restricted by your Workspace administrator. Test the URL in a signed-out browser; it should return API ready.
7. On code changes: Deploy > Manage deployments > Edit > New version > Deploy.

## 3. GitHub Pages
1. Create a repository. Upload ONLY files inside github-public into the root.
2. Set API_URL in config.js to your deployed /exec URL, retaining the quotes.
3. Settings > Pages > Deploy from branch > main > /(root) > Save.
4. Open the published HTTPS Pages address on a phone.
No GitHub account or Google login is required for participants. Do not use file:// to test fetch.

## 4. Test with synthetic identities
The DEMO session starts enabled with no date restrictions. Code: 2468.
- ADAM CONTOH — IC4 1111
- BALQIS CONTOH — IC4 2222
- DANIAL CONTOH — IC4 3333
Type ADA, BAL or DAN, choose the name, enter its IC4, select UJIAN SISTEM, enter 2468. The record should appear with status TEST.
Use three DIFFERENT browser profiles/devices to test all three identities: one browser identity is bound to ONE participant for the entire programme.
Try wrong IC, wrong session code, duplicate submit, another name on same browser, same name on another browser, name search with fewer than 3 letters, walk-in, closed session, and network retry. A duplicate for the same identity/session/device returns the existing result without appending another row.
No automatic network resubmission: explicitly retry with the same details if unsure.
Before real use: set DEMO Enabled to FALSE; remove TEST participant rows and TEST attendance rows after testing. Test with several phones, then simulate the expected burst.

## 5. Real sessions
There are 54 timetable entries (12–21 December), excluding dash/blank slots, plus DEMO. Based on the supplied timetable images. The year is ASSUMED 2026: confirm it before use. Verify all subject labels and times against the original posters.
All real sessions initially have Enabled FALSE for safety. Each has a pre-generated four-digit code stored ONLY in the private Sessions sheet. Set Enabled TRUE for the session(s) you want to permit. The supplied OpensAt/ClosesAt additionally restrict attendance to that session's start/end time, Malaysia UTC+08:00.
For a short check-in window, edit OpensAt and ClosesAt to the desired ISO timestamps (e.g. 2026-12-12T08:15:00+08:00 through 2026-12-12T08:20:00+08:00). Keep them as plain text. Both Enabled and time window must permit entry. Blank date fields mean no date restriction. Change code by editing Code privately. Never place codes in frontend JavaScript.
Choose a session explicitly; the code is checked against that session. There is no public session-code endpoint.

## 6. Walk-ins and administrator corrections
Walk-ins enter a full name and any actual first-four IC digits. These cannot be checked against an existing registration, so attendance is PENDING, not confirmed. Walk-ins are added to Participants as WALKIN, bound to this browser, and become searchable on later visits. Do not treat pending entries as confirmed.
Verify in person, then change Type in Participants from WALKIN to REGISTERED to approve future entries. Review existing PENDING Attendance rows separately and set them PRESENT if appropriate. Incorrect self-entered IC4 should be corrected privately after verification.
Replacement phone/browser: verify identity, then clear that participant's DeviceID in Participants. Their next successful NEW-session check-in binds the new browser. An already-recorded session on the old browser remains protected; handle corrections manually. For testing a fresh identity, use a separate browser profile, not a reset button exposed to participants.

## 7. Limits and security
- The device ID is a random browser-local identifier, NOT hardware identity. Clearing storage, private browsing or another browser can bypass device-only restrictions. Existing participant-to-browser binding adds a hurdle but is not proof of identity.
- No login, no QR, no location. A shared code and four IC digits cannot prove physical presence. Short code windows and occasional in-person checks remain necessary. Four IC digits are weak identity hints, not secure passwords.
- Name search is public to anyone with the app link (minimum 3 characters; maximum 30 results). It does not expose IC prefixes or device bindings. This is not a confidential directory: restrict the audience and obtain appropriate permission for this use.
- Five invalid IC/code attempts from the same browser ID are temporarily throttled for roughly five minutes using Script Cache. This is best-effort only, not a security boundary; resetting device IDs can evade it.
- Apps Script uses a short lock around validation/write operations. Busy users receive an explicit retry error. Browser timeouts do NOT imply a failed save; duplicate handling protects retries.
- GitHub hosts the UI, but submissions and searches still consume Apps Script quotas. Hosting the UI on GitHub does NOT remove backend concurrency limits. A 50-person burst must be tested; no throughput guarantee.
- Browser-to-Apps-Script uses a simple text/plain POST with redirects and checks the returned JSON before claiming success. Do not switch to no-cors (it hides the result). If your browser/account setup blocks the response, diagnose deployment/CORS rather than falsely reporting success.
- This is a ready-to-configure starter, not a penetration-tested production service. Keep retention minimal, control Sheet access, and delete attendance/IC prefixes when no longer needed.

## Architecture
GitHub Pages HTML/CSS/JS -> Apps Script doPost -> restricted Google Sheet.
No tokens granting GitHub or Google account access are embedded in frontend files.

## Sources
Google Apps Script Content Service: https://developers.google.com/apps-script/guides/content
Google Apps Script LockService: https://developers.google.com/apps-script/reference/lock/lock-service
