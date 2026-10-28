# CBRIN Smart Event Space Platform — Final Delivery Plan

**Client:** Canberra Innovation Network (CBRIN)  
**Project:** ANU TechLauncher 2026  
**Plan prepared:** 28 October 2026

## 1. Delivery Objective

The goal is to formally transfer the CBRIN Smart Event Space Platform from the development team to CBRIN, ensuring that the client receives not only the software and documentation, but also a **working, tested, recoverable system that staff can operate and maintain independently**.

Delivery is complete when:

- The final software release is identified and verified on CBRIN's Raspberry Pi.
- All core functionality has been tested on the actual room hardware.
- Installation, startup, troubleshooting and backup procedures have been verified.
- Documentation and source code match the delivered system.
- CBRIN staff understand how to operate the platform.
- Outstanding limitations have been disclosed and accepted.
- CBRIN acknowledges receipt of the deliverables and confirms the handover outcome.

## 2.Delivery Schedule

| When | Work | Completion evidence |
|---|---|---|
| **Day 1 — Release and deployment verification** | Phase 1: confirm the deployed Git release and repository information. Phase 2: inspect the Raspberry Pi, network, systemd service, Chromium kiosk and LED display; observe reboot behaviour. | Verified release candidate SHA, deployment configuration record, startup observations and photographs/screenshots. |
| **Day 2 — Testing and documentation finalisation** | Phase 3: carry out on-site functional UAT, test persistence and reconcile UAT discrepancies. Phase 4: verify backups, recovery and security. Phase 5: update all documents and prepare the delivery archive. | Completed technical/test fields in the acceptance checklist, test evidence, backup/recovery records and package prepared for client review. |
| **Day 3 — Client handover and acceptance** | Phase 6: demonstrate the platform and train CBRIN staff. Phase 7: review limitations, transfer access/ownership, record acceptance and add the signed checklist to the final archive. | Client walkthrough evidence, CBRIN acceptance decision, named maintenance owners and signed handover record (if accepted). |

**Execution order:** Phase 1 → Phase 2 on Day 1; Phase 3 → Phase 4 → Phase 5 on Day 2; Phase 6 → Phase 7 on Day 3. If a mandatory check fails, record the issue rather than silently marking it passed. A material unresolved problem may require deferring Day 3 acceptance.

---

## 3. Phase 1 — Release Freeze
**When:** Day 1 (first; release verification)  
**Owner:** Development team technical lead

### A. Identify the Actual Deployed Version

On the CBRIN Raspberry Pi, open Terminal and run:

```bash
cd /opt/events-room
git rev-parse HEAD
git branch --show-current
git status --short
```

Record the resulting commit SHA, branch and any uncommitted local modifications.

Compare the result with the release recorded in your documentation. If they differ, determine which version has actually been tested and accepted. Avoid running `git pull` on the live installation merely to make it match GitHub.

### B. Establish the Release Record

Confirm the following in `SOURCE_CODE.txt`:

| Field | Required value |
|---|---|
| Repository | `XuanXuanxuannn/events_room_interface` |
| Application | `events-room-server` |
| Version | `1.0.0` (as declared in `package.json`) |
| Release commit | Actual verified deployed SHA |
| Installation path | Actual path on the Raspberry Pi |
| Deployment date | Actual installation or go-live date |
| Maintenance owner | Named individual or organisation |
| Source access | Confirm CBRIN can access the repository |

Treat the verified SHA as the release candidate on Day 1. After the Day 2 on-site checks pass, preferably create a permanent release tag for that exact commit before Day 3 handover.

### C. Align the Documents

Record the verified release candidate in `SOURCE_CODE.txt` on Day 1. On Day 2, update the Installation and Recovery Guide and Technical Handover Report to identify the release that passed on-site verification.

Replace the Technical Handover Report's cover-page draft status only after the Day 2 deployment checks have been completed. Ensure the installation commands reproduce the chosen release rather than whichever commit happens to be on `main` later.

**Phase 1 completion gate (Day 1):** The team has identified the deployed release candidate, recorded its SHA, and can explain how to reproduce that version. No client approval is claimed yet.

---

## 4. Phase 2 — Raspberry Pi Deployment Verification

**When:** Day 1 (after release verification)  
**Owner:** Deployment/technical lead  
**Location:** CBRIN event room

### A. Record Physical and Software Configuration

Your report contains hardware and network details that still need site verification.

| Item | What to confirm |
|---|---|
| Raspberry Pi | Model, RAM and OS version |
| Linux account | Actual service username |
| Storage | Application path and free space |
| LED wall | Resolution, orientation and active input |
| HDMI | Pi connection, presenter cable and input selection |
| Network | Wi-Fi/Ethernet, LAN IP and permitted client access |
| Server | Node.js version, service configuration and port |
| Conversion | LibreOffice installed and operational |
| Kiosk | Chromium startup and fullscreen behaviour |

Take one labelled photograph of the Pi/HDMI installation and screenshots of the relevant display and service settings.

### B. Test Backend Startup

Run:

```bash
sudo systemctl status events-room
sudo systemctl is-enabled events-room
curl -k https://localhost:3000/api/health
hostname -I
```

**Expected results:** The service is active and enabled, the health endpoint responds successfully, and the Pi has a usable LAN address.

Inspect the systemd unit to ensure its username and executable paths match the device:

```bash
sudo systemctl cat events-room
```

The supplied unit assumes a user named `pi`. Check the real account rather than assuming it is correct.

### C. Test Automatic Startup After Reboot

1. Restart the Raspberry Pi using a normal system reboot.
2. Confirm that the Node.js service starts without running `npm start` manually.
3. Confirm that Chromium opens automatically on the LED wall.
4. Confirm that the idle billboard is visible and rotating.
5. Confirm that a second device can access the Admin page.

The current report distinguishes **server restart** from **Chromium kiosk startup**. Automatic kiosk startup has not yet been established by the supplied evidence.

If kiosk autostart fails, configure and test it before handover where unattended operation is required. Otherwise document manual startup as an explicitly accepted limitation.

**Phase 2 completion gate (Day 1):** Live configuration and startup observations are recorded. Any kiosk issue requiring remediation is flagged for Day 2 testing and Day 3 client discussion; client acceptance occurs on Day 3, not Day 1.

---

## 5. Phase 3 — Functional and Operational Tests (Day 2)

**When:** Day 2 (morning)  
**Owners:** Test lead and deployment lead

### A. Final On-Site Test Matrix

Use `Final_Deployment_and_Acceptance_Checklist.docx` to record outcomes.

| Test | Procedure | Pass criteria |
|---|---|---|
| Admin access | Open `/admin` and sign in | Correct credentials give access to staff controls |
| Idle display | Start `/idle` on the LED wall | Slides render and rotate correctly |
| Content management | Upload and delete an idle slide | Changes appear on the physical display |
| Wireless joining | Connect → Wireless; join by QR/link | Presenter enters the correct room |
| PDF presentation | Upload, start and change pages | Presentation appears and synchronises |
| PowerPoint presentation | Upload a PPT/PPTX | File converts and displays successfully |
| Screen sharing | Start sharing from desktop Chrome/Edge over HTTPS | Shared content appears; stopping works |
| HDMI fallback | Choose HDMI and connect a laptop | Physical display shows laptop output after correct input selection |
| Disconnect | End presenter session and disconnect Admin | Actual room and display state matches documented behaviour |
| Restart persistence | Upload test content, restart server | Previously saved content remains usable |
| Cold reboot | Reboot Pi | Server returns and documented kiosk behaviour is observed |
| LAN access | Open Admin from another room-network device | Page is reachable over HTTPS |

Each test should record the **tester, date, pass/fail result and supporting evidence**. A screenshot of the Admin page is not sufficient proof that content appeared correctly on the physical LED wall.

### C. Preserve Test Evidence

Use a small evidence folder with meaningful filenames:

```text
Acceptance_Evidence/
  01_Release_Verification.txt
  02_Service_Status.png
  03_Cold_Boot_LED.jpg
  04_Idle_Billboard.jpg
  05_Admin_Upload.png
  06_Wireless_Connection.png
  07_Presentation_LED.jpg
  08_Screen_Sharing.png
  09_Backup_Result.txt
  10_Recovery_Verification.txt
```

These are proposed filenames. Include a file only when its corresponding test has actually been performed.

**Phase 3 completion gate (Day 2):** Core functionality has been verified on site, UAT discrepancies are reconciled or tracked, and actual results are recorded in the checklist for Day 3 client review.


## 6. Phase 4 — Backup, Recovery and Security Checks (Day 2)

**When:** Day 2 (after functional testing)  
**Owner:** Technical lead

### A. Verify Backups

Create a backup using the documented command:

```bash
cd /opt/events-room/server
npm run backup
```

Confirm that the backup contains the SQLite database and the uploaded and converted file directories. Copy it to a secure location **outside the Raspberry Pi**.

The standard backup does not include the live `.env` file or HTTPS certificates. Arrange for these to be retained securely if CBRIN needs full-device recovery.

### B. Verify Restoration

Prefer testing restoration on a separate copy of the deployment or during an approved maintenance window. The documented procedure replaces existing files and database contents, so **do not run it destructively on the live system** without authorisation and a verified backup.

Confirm that the restored system can access saved slides, presentations and application records.

### C. Verify Security and Maintenance Ownership

Before handover:

- Confirm that the sample admin password and `SESSION_SECRET` have been replaced.
- Confirm that port 3000 is accessible only through the intended trusted network.
- Confirm that authorised CBRIN personnel can access the Raspberry Pi and repository.
- Agree who runs and checks backups, where off-device backups are stored and how long they are retained.
- Agree who manages presentation uploads and retained files after events.

**Phase 4 completion gate (Day 2):** Backup evidence and recovery-test results are recorded. Any unverified restoration step is explicitly identified, and a proposed CBRIN maintenance owner is recorded for confirmation on Day 3.

---

## 7. Phase 5 — Documentation and Package Preparation (Day 2)

**When:** Day 2 (after verification; prepare for Day 3 handover)  
**Owner:** Documentation lead

Use the updated documents with corrected cross-references and integrate the Day 1 deployment details and Day 2 test evidence. The repository README upload-limit correction is already committed. Assemble the package by the end of Day 2, leaving the client-signature fields blank until Day 3.

### Final Delivery Files

| Deliverable | Purpose | Status/action |
|---|---|---|
| Technical Handover Report | Architecture, database, hardware, software, risks and limitations | Existing; final review |
| Staff Quick Start Guide | Illustrated daily operation and staff troubleshooting | Existing; final review |
| Installation and Recovery Guide | Deployment, systemd, kiosk, diagnostics, backup and restore | Existing; final review |
| UAT Test Cases | 18-test workbook with clarified results | Review/verify |
| `SOURCE_CODE.txt` | Release SHA, version, deployment and maintenance information | Complete fields |


Before exporting and packaging:

- [ ] Remove the draft status once the release has been verified.
- [ ] Complete unresolved hardware and network placeholders, or clearly label them outstanding.
- [ ] Update the Technical Handover Report's Section 12 package index to reflect actual files.
- [ ] Check references and filenames in all guides.
- [ ] Ensure UAT results correspond to actual tested behaviour.
- [ ] Remove credentials, private keys and other sensitive configuration from the unrestricted delivery archive.

**Phase 5 completion gate (Day 2):** The documentation is consistent with the verified release, and the handover package is prepared for client review and sign-off on Day 3.

---

## 9. Phase 6 — Formal Acceptance and Ownership Transfer (Day 3)

**When:** Day 3 (immediately after the walkthrough)  
**Owner:** Team lead and authorised CBRIN representative

Use the **Final Deployment and Acceptance Checklist** for the final decision.

| Outcome | When to use |
|---|---|
| **Accepted** | All mandatory checks passed, and deliverables are complete |
| **Accepted with exceptions** | CBRIN explicitly accepts identified non-critical limitations, with owners and agreed actions recorded |
| **Deferred** | Important deployment, functionality, recovery or access issues remain unresolved |

### Conditions for a Successful Handover

At minimum, demonstrate that:

1. The application runs reliably on the installed system.
2. Staff can access Admin.
3. A presenter can connect and display material on the physical LED wall.
4. Persistent content survives the expected restart procedure.
5. Recovery instructions are usable.

Use the Day 2 test record to support the Day 3 acceptance decision. The signed record should include the deployment date, installed Git SHA, final test results, outstanding issues, delivery team representative, CBRIN representative and acceptance date. Insert the signed document into the final archive after the meeting.

A successful handover does **not** require claiming unimplemented stretch goals were delivered. Room booking and sound/AV presets must retain their actual delivery status.

### Ownership Transfer

| Responsibility | Owner to establish |
|---|---|
| Day-to-day room operation | CBRIN nominated staff |
| Admin credentials and access | CBRIN authorised administrator |
| Source code and future changes | Nominated maintainer |
| Backups and restoration | CBRIN technical owner |
| Network, Raspberry Pi and hardware | CBRIN IT/facilities or agreed provider |
| Future enhancements and bug fixes | As separately agreed |

Do not imply the student team will provide indefinite technical support unless explicitly agreed.

---

## 10. Final Risk and Issue Management

| Risk | Proposed treatment |
|---|---|
| Chromium does not start automatically after a reboot | Configure/test kiosk autostart or obtain explicit acceptance of manual startup |
| Disconnecting Admin does not return the physical wall to the billboard | Document the exact procedure and demonstrate it to staff |
| Wireless presentation fails on a restricted guest network | Verify same-LAN access and keep HDMI fallback available |
| PowerPoint conversion is slow or unavailable | Verify LibreOffice; provide PDF as fallback |
| Raspberry Pi storage fails | Maintain verified off-device backups and a recovery owner |
| Administrator credentials remain at example values | Change credentials before delivery and transfer securely |
| Delivered version differs from documented version | Record actual SHA and reconcile release references |

Unavailable core presentation functions, failed server startup, missing administrative access or an unrecoverable system are reasons to **defer acceptance** until corrected. Other limitations may be acceptable if CBRIN understands and explicitly agrees to them.

---

## 11. Final Delivery Readiness Checklist

Use this as the last internal review before sending the archive and requesting signatures. Tick an item only once it is supported by actual verification.

### Software and Deployment (Day 1)

- [ ] Exact Raspberry Pi Git SHA verified.
- [ ] Final release identified and documented.
- [ ] Server and physical display startup checked.
- [ ] Network, hardware and runtime configuration recorded.

### Testing and Recovery (Day 2)

- [ ] Core functions tested on the physical LED wall.
- [ ] Data persistence after restart verified.
- [ ] Backup created, secured and restore procedure verified.

### Documentation and Access (Day 2 preparation; Day 3 transfer)

- [ ] All handover documents reviewed and consistent.
- [ ] Release manifest and checklist completed.
- [ ] Repository and administrator access transferred securely.
- [ ] CBRIN maintenance and backup owners identified.

### Client Handover (Day 3)

- [ ] Final archive delivered.
- [ ] Acceptance outcome recorded.

---
