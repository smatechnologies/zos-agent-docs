# Sources

The source repository these docs are written from, and the releases they have been checked
against. The Classic docs refresh in smatechnologies/landing-page (`automation/run-refresh.sh`)
reads this file, and the refresh (`automation/refresh-prompt.md` there) writes it. Nothing here is
published: the site mirrors `docs/`, `static/` and `sidebars.js` only.

## Source repository

- **Product:** z/OS Agent
- **Repo:** https://github.com/Continuous-GHE/Agent-zOS (private)
- **Integration branch:** `develop`. Code there is not documented until a release contains it.
- **A release is** a merge of `staging/<version>` into `master` (the version comes from the merge's subject).
- **Clone:** the automation's own, at `~/src/classic-sources/Agent-zOS` unless `REFRESH_SOURCE`
  says otherwise. Cloned without a checkout and never written to. Never a developer's working clone.

## Release ledger

Every release listed here has been handled: documented by the refresh, or already covered by the
docs when the automation was installed. A release in the source that is **not** listed is a new
release, and the next run documents it. The refresh adds each version it documents, newest first.
**Never remove one**: the run would document that release again.

<!-- release-ledger:start -->
23.01.01
21.01.08
21.01.06
21.01.05
21.00.03
20.01.02
19.1.0
<!-- release-ledger:end -->

## Baseline (2026-12-17)

The automation was installed on 2026-12-17. The newest release in the release notes is **23.01.01**. Releases up to it are in the ledger.

Nothing released is missing from the release notes.

The pages were **not** re-verified against the latest release at install; the first weekly full
check does that.

**Setup note:** Releases are staging merges into master (staging/23.01.01, Oct 2023), which match the versions the docs use. Tags use a different spelling (23.1.1).

## Upcoming on `develop`

Rewritten by each weekly full check: doc-impacting changes on `develop` that no release
contains yet. Early warning for writers, not documentation.

Checked 2026-12-17 against 23.01.01 (`develop` is 50 commits ahead; most are internal maintainer docs, build and LzLabs-removal work with no doc impact).

- 3548ac6 (no ticket): the `LSAMLOG` GDG name drops the version (middle) qualifier. Pages: installation/process.md (STAGE1 dataset table, INITLOG), installation/checklist.md, customization.md (sample PROC RECLOG DD), reference/multiple-lsams.md.
- OCAG-574 (d58ff49, 0d313f8): XPUSER01 return codes 4 (use altered buffer) and 12 (cancel, `/*DEL`) take effect; invalid codes become 12. Pages: advanced-features/xpuser01.md, machine-messages.md (XPS801E, XPS801A). **Restore** the passages removed on 2026-12-17: xpuser01.md said RC 4 "Use altered buffer", RC 12 "Cancel submission" with a `/*DEL` warning, "any other code is forced to RC=12", and listed XPS801A for RC 12; machine-messages.md said XPS801E valid codes are 0, 4, 8 or 12 and an invalid code is treated as 12, and XPS801A "or XPUSER01 returned return code 12".
- ZOS-349 (94ff599, 042682a): XPS120E texts change from "Read Error - " / "Edit Error - " to the colon form, and "Edit Error - User Not Authorized" splits into "OpCon user not known to host security" and "User not permitted to update library". Page: machine-messages.md. **Restore** the two rows removed on 2026-12-17 (with the link to customization.md#opcon-userid-in-the-zos-agent).
- f5722bd (no ticket): new `%%TU` protocol command that validates a z/OS batch user ID. Page: customization.md (OpCon userid in the z/OS Agent), if it is customer-visible.
- OCAG-495 (08be327): XPSCOMM and XPSTRACK link-edited to accept long PARMs. Pages: advanced-features/xpscomm.md (Character limits), advanced-features/xpstrack.md.
- OCAG-842, OCAG-843, OCAG-1082, 75b94b9: the release package gains a `samples/` folder (cmdlist.rexx, XPUIDFIX sample, bldjcl.rexx for REXX-built JCL through a prerun, README). Pages: advanced-features/cmdlist.md ("Where to get it" — the 2026-12-17 check replaced the GitHub link with "contact Continuous support"; restore a package location), advanced-features/mapping.md (XPUIDFIX), possibly a new page for REXX-built JCL.
- 528f5fe (no ticket): cmdlist.rexx checks that the console session activated. Page: advanced-features/cmdlist.md (restore "51 lines of REXX" only if the line count is still wanted).

## Delta history

Newest first. One entry per release documented: the release, its previous release, the pages
changed and the tickets behind them, and the tickets judged to have no doc impact.

*None yet.*

## Coverage

What the released product has that no page documents yet. Rewritten by each coverage check (weekly full check, or `--backfill`).

2026-12-17 at 23.01.01: about 330 items inventoried (XPSPRMxx keywords, SMAFT keywords and options, console commands, agent and ISPF messages, shipped programs and members, DD names, platform requirements), 280 covered, 43 written this run, 14 still missing. Counts are approximate where the inventory grouped related members.

Still missing:

- `MAINT`, `RETAIN`, `REFRESH` maintenance jobs (INSTLIB) — installation/ (needs a person: they conflict with installation/overview.md "maintenance is applied by installing a new release", and MAINT uses symbols BUILDJOB never sets)
- Upgrading from a previous release (`F lsam,REPEXIT`, REMOVEX, parallel test with another XPSID; in the shipped installation PDF) — installation/
- XPUSER05 pre-submission exit (called once per job; nonzero RC cancels with XPS801A) — advanced-features/xpuser01.md or a user-exit page; operations.md says REPUSER1 is the only exit
- `UIDFLDS` and `UIDPROF` INSTLIB members — advanced-features/mapping.md
- IVPJOB21–IVPJOB29 and IVPPROC2 (second IVP set) — installation/verifying.md
- SMF type 17 (scratch) records used for dataset triggers — installation/checklist.md SMF section, reference/uss-and-zfs.md
- SMF exits the agent adds dynamically (IEFUJV, IEFU83, IEFUSI, IEFU84 per subsystem) — customization.md SMF section
- EXEC `PARM=` forms on the agent PROC and parameter error handling (XPS024E at start-up, XPS022W on MODIFY) — customization.md
- `LOG-UNIT` / `LOG-VOLUME` validation messages — customization.md
- If the RECLOG DD is absent the log goes to SYSOUT — operations.md logging section
- XPSID taken from step names `XPS$x`, `LSAMx`, `XPSPLEXx` — reference/multiple-lsams.md
- DJF details: `--IF` comparisons ignore case; only `--SET`, `--GET`, `--MSG` are processed in an included member — reference/djf.md
- XPSUPDTE utility (SYSUT1/SYSUT2/SYSPRINT) — installation/checklist.md or a utilities page
- Supported z/OS levels: neither the build nor the code declares one (release notes state 1.11–3.1) — installation/checklist.md (needs a person)

Left out on purpose: `F lsamname,SUBQ` and `F lsamname,LOGQ` (internal service commands); XPS034E (conflicting evidence that it is ever issued); XPSACTRT / XPS999I (assembled out of the release); `$AUTOLOG` (behaves as `$CONSOLE` because its control field is never set).

## Full-check history

Newest first. One line per weekly full check, even when nothing was wrong.

- 2026-12-17 at 23.01.01: 34 pages checked, 22 corrected.
