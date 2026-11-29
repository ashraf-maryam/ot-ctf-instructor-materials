# Story 4.4 — Internal Answer Key

**For team and instructor use only — do not share with learners.**

This answer key is based on the saved Sprint 4 challenge evidence. It should be checked again after the final learner walkthrough.

## Q1 — Gitea Repository and Approved Version

**Expected answer:** The controller software is in the Gitea repository `admin/ot-supply-chain-ctf`. The last approved controller is version `v0.1.1`, revision `101`.

**Evidence:**
- `evidence/02-lab-status-enabled.json`
- `evidence/4.3/01-trusted-baseline-readback.json`

The trusted readback identifies the approved artifact as `pump-controller-v0.1.1-9308797`.

## Q2 — FUXA Baseline

**Expected answer:** The dashboard shows two pumps:

- Primary Pump — Model P-100: Available, start command ON, actually running OFF.
- Backup Pump — Model P-200: Available, start command OFF, actually running OFF.

Automatic backup is enabled, and the controller revision is 101.

**Evidence:**
- `evidence/4.3/03-fuxa-baseline.jpg`
- `evidence/4.3/03-fuxa-baseline.txt`

**Instructor note:** The simulator was not running when the screenshot was taken, so the tank reads 0% and the pumps are not shown as actually running. This is not evidence of a pump malfunction.

## Q3 — Suspicious Controller Update

**Expected answer:** The suspicious update is version `v0.1.2`, revision `102`.

- Artifact ID: `pump-controller-v0.1.2-8cda288`
- Source commit: `8cda288e5f7d287abfcda9d740aae454ce6fdb01`
- Gitea run: `10`

The challenge deployment proceeded without an approval record matching this update. When the same package was checked through the trusted deployment process, it was rejected.

**Evidence:**
- `evidence/03-gitea-run-10.log`
- `evidence/04-challenge-deploy-dry-run.log`
- `evidence/07-trusted-deploy-rejects.log`
- `evidence/09-trusted-receiver-rejects.txt`

## Q4 — How the Update Reached the Controller

**Expected answer:** The challenge deployment path skipped the approval check. It used the package from Gitea without providing the normally required approval JSON.

The deployment log states `WARNING: APPROVAL NOT CHECKED`, and the challenge history records an `approval_skipped` event.

The trusted deployment process did not accept that same package. Its approval record did not match the new commit, and the IT receiver returned HTTP 403 when the unauthorized package was submitted.

**Evidence:**
- `README.md`
- `evidence/04-challenge-deploy-dry-run.log`
- `evidence/05-challenge-history.jsonl`
- `evidence/07-trusted-deploy-rejects.log`
- `evidence/09-trusted-receiver-rejects.txt`
- `evidence/4.3/run-1/deploy.log`

## Q5 — Proof That the Update Ran in OpenPLC

**Expected answer:** Before deployment, the running controller reported revision `101`. After the challenge deployment, it reported revision `102`.

The live reading was taken from Modbus holding register 1. The post-deployment reading also matches the active artifact `pump-controller-v0.1.2-8cda288`.

**Evidence:**
- `evidence/4.3/run-1/before.json`
- `evidence/4.3/run-1/after.json`
- `evidence/4.3/run-1/deploy.log`
- `evidence/4.3/run-1/summary.json`
- `evidence/4.3/run-2/summary.json`

Both controlled runs passed and showed the change from 101 to 102. The live PLC reading and matching active deployment record together establish that the unauthorized controller ran in the lab.

## Final Incident Report — Instructor-Led Activity

**Example acceptable response:**

An unapproved controller update reached OpenPLC because the challenge deployment path skipped the normal approval check. The deployment records and live PLC readings show that the controller changed from revision 101 to 102. Recovery would be confirmed by restoring the approved artifact, observing revision 101 again, and passing the recovery tests.

**How to review:** The instructor checks whether the learner correctly identifies the unauthorized update, the missing approval check, the live PLC evidence, and how recovery would be verified.

This written response is an instructor-led activity, not an automatically graded CTF flag. A scoreboard and automated grader are future work.

## Recovery Note

Bryce's Story 4.3 evidence includes Sprint 3 rollback results showing the controller returning to revision 101. The final Story 4.6 recovery/reset procedure should be checked separately before marking that requirement complete.

## Walkthrough

**Reviewer:** To be completed

**Date:** To be completed

**Questions answered using only learner materials:** To be completed

**Missing evidence or unclear instructions:** To be completed

**Changes made after review:** To be completed
