# M5 — Bounded User Validation

> M5 is by invitation. A copy of this page on a pull-request branch is for review. For a session, use the main-branch page after the organizer confirms the program is open.

[Back to the External User Validation Center](../README.md)

## What are we testing?

M5 studies the first hands-on experience of producing and reading a local governance report from a fixed, public, synthetic sample. We welcome your independent observations, including where you get stuck or decide to stop. Participation is voluntary and the walkthrough is free. Please confirm eligibility and the private feedback channel with the study organizer before starting.

| Item | Scope |
| --- | --- |
| Release under test | `@veeduzyl/mindforge-guard@7.0.1` (published npm release) |
| Desktop environment | Windows 10/11, Windows PowerShell 5.1, Node.js 24.x; record the actual versions, including npm |
| Input | Public synthetic HR Self-Service Agent Sample Pack v0.1 only |
| Output | Pack validation output and First Governance Report Preview (JSON) |
| Participant material | English Participant Pack v0.1; intended for first-time hands-on users with prior conceptual familiarity |

Use the standalone synthetic sample and the JSON report path. The official guide also describes other workflows. Source checkouts, live agents and later HTML renderers are outside this session.

## Participant categories

Tell the organizer which description applies and record prior exposure to Guard, documentation, demonstrations, concepts or reports, and any CLI use. Experienced technical reviewers may also be first-time hands-on users; record both facts where applicable rather than silently treating them as a product-naive cohort.

| Category | How findings are interpreted |
| --- | --- |
| First-time user without prior product knowledge | Candidate for an independent, uncoached first-user session under a separately approved protocol and appropriate materials |
| First-time hands-on user with prior conceptual familiarity | Appropriate for this English v0.1 package; informative about onboarding and first use, not a blind or product-naive study |
| Experienced technical reviewer | Technical review and friction findings; not interchangeable with product-naive first-use evidence |
| Returning user | Repeat-use and improvement findings; not first-use evidence |

The organizer will keep results separated by cohort, version and study path. This package alone cannot satisfy a gate that requires no prior product knowledge.

## Download the participant materials

- [Participant Pack EN v0.1 (ZIP)](MindForge_Guard_M5_Participant_Pack_EN_v0.1.zip)
- [Participant Pack SHA-256](MindForge_Guard_M5_Participant_Pack_EN_v0.1.zip.sha256)

Verified participant archive — `MindForge_Guard_M5_Participant_Pack_EN_v0.1.zip` (49,526 bytes).

Verified participant archive SHA-256

```text
7f2a26ae8e850af9da0cc1a924d82038543d060acdc9d00cee6077688162fb98
```

If GitHub opens a file page, choose **Download raw file**. In Windows PowerShell 5.1, open the folder where you saved the participant ZIP and calculate its digest before extraction.

```powershell
Get-FileHash -LiteralPath '.\MindForge_Guard_M5_Participant_Pack_EN_v0.1.zip' -Algorithm SHA256
```

Compare the hexadecimal digits with the participant checksum above. Uppercase and lowercase letters are equivalent. If the digits differ or the download cannot be verified, stop and tell the organizer privately.

The archive contains a participant README, a Windows smoke runner, a blank Word observation sheet, and the sample manifest and checksum. Download the sample ZIP separately.

### Separate synthetic Sample Pack

The public sample is a different archive. Use the fixed [Sample Pack download](https://raw.githubusercontent.com/veeduzyl-hue/mindforge-guard/f4ce0fba170bfb85e95f3be1e244f56ffe20a618/downloads/mindforge-guard-hr-self-service-sample-pack-v0.1.zip), [sample checksum](https://github.com/veeduzyl-hue/mindforge-guard/blob/f4ce0fba170bfb85e95f3be1e244f56ffe20a618/downloads/mindforge-guard-hr-self-service-sample-pack-v0.1.zip.sha256), and [sample manifest](https://github.com/veeduzyl-hue/mindforge-guard/blob/f4ce0fba170bfb85e95f3be1e244f56ffe20a618/downloads/mindforge-guard-hr-self-service-sample-pack-v0.1.zip.manifest.json). These are the sample references used by the supplied runner.

Sample archive: `mindforge-guard-hr-self-service-sample-pack-v0.1.zip` (8,356 bytes).

Sample archive SHA-256:

```text
1c0c7d4c26f564294c0024a0412ebf2f03288484002e8b61716526153eafb6bf
```

Do not compare the participant ZIP with the sample ZIP checksum. Use a new empty local folder and keep the extracted synthetic pack unchanged; do not add unrelated files, links, production data or other material. Do not download the full repository or any source bundle for this session.

## Start with your own manual walkthrough

Start the timer when you open `00_README_M5_Participant.txt`. Follow its manual walkthrough independently. Use the standalone Sample Pack route for `hr-self-service-agent` and the Windows PowerShell 5.1 instructions in the [official First Governance Report guide](https://github.com/veeduzyl-hue/mindforge-guard/blob/6cfc5fbc109c9d39ea6c592c121c419f81009051/docs/product/current/first-governance-report.md). Record any additional help you look up or receive. The organizer should not coach you during an independent attempt, except to stop for safety or privacy.

If a step fails, record it and stop if necessary. Stop if a step would require changing ExecutionPolicy or system PATH, elevated privileges, overwriting an installation, disabling protections, or bypassing network restrictions. Do not enter or share credentials. No live workflow or production system is part of this session.

### Optional automated smoke path — separate from human evidence

The original v0.1 readiness record and the review of this distributed script cover static inspection. Execution of this script on a participant’s Windows 10/11 desktop remains unverified. Earlier hosted Windows Server and Linux checks cover separate automated runs.

The runner is optional. Without arguments it displays a dry-run plan. Its explicit `-Execute` mode downloads public artifacts, installs the pinned package in an isolated npm prefix, and writes local results under `%TEMP%`. Leave `-Execute` off by default. If you choose to use it after the manual attempt, agree the separate execution scope with the organizer, review the script first, and record its receipt separately. Never bypass your organization's or device's security policy. Machine timing and machine PASS cannot substitute for human timing, comprehension or acceptance.

## What to record

Use the blank observation sheet and add independent findings in your own words. Record the actual environment and any deviations, along with:

- installation and onboarding experience, including points of confusion or failure;
- elapsed human time from opening instructions to first opening the report, or the time and stage at which you stopped;
- evidence preparation effort and sample acquisition/extraction time (the input is prebuilt, not representative of real-workflow preparation);
- manual command count, help lookups, errors, retries, restarts and assistance;
- report readability, understanding of evidence limits and the non-enforcement boundary;
- perceived usefulness, reasons, and willingness to use it again (including a decision not to reuse it).

Explain any report status you encounter in your own words. Do not ask the organizer to supply model answers. Do not replace your observations with automated timings or a preferred verdict.

## What to return — privately, if you choose

| Artifact | Evidence type |
| --- | --- |
| Human observation sheet | Human time, effort, comprehension and friction |
| Automated smoke receipt, if separately run | Machine execution evidence only |
| Pack validation output, if produced | Validation result for the fixed synthetic input |
| Governance Report Preview, if produced | Local report for human review, not approval |
| Optional redacted screenshots | Supporting observations only |
| Independent participant findings | Your own assessment, including failure or an incomplete attempt |

You may return only your manual observations, an incomplete sheet, or an account of why you stopped. The original observation sheet pairs a completed sheet with a reviewed machine receipt for formal M5 acceptance. The organizer reviews eligibility and those criteria separately. You can submit feedback without running the smoke script. Record which artifacts were not produced. Use a participant code and reply privately to the organizer who invited you. Share files only through the channel you agreed on before starting. Automated receipts can include absolute paths and diagnostics. Confirm the collection purpose, access, retention and withdrawal arrangements with the organizer before sending anything.

Never upload feedback, receipts, reports or screenshots to a public GitHub issue, discussion, comment or repository. Do not send personal information, real employee or customer data, credentials, tokens, API keys, original private logs, unredacted local paths, unauthorized receipts, private communications or other nonpublic project assets. Keep original files locally and unchanged. When redaction is needed, return a separately labelled copy and describe what was removed. If safe redaction is not possible, do not send it. Participation does not authorize publication or quotation of your artifacts.

## How results are interpreted

A successful run is not a completed human study. Independent human findings, consent, eligibility, actual time and effort, returned artifacts and comprehension are reviewed separately. This synthetic session does not establish real-workflow value or an independent fair comparison of incremental product value under CH-01. It does not establish interoperability, certification, endorsement, production assurance or execution authority. Guard provides local review evidence; it does not approve, block, deploy, certify or control execution.
