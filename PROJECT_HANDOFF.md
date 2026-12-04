# Clinical Neurology Portfolio — editing and maintenance

Updated 7 September 2026. This folder is the static teaching-material repository and GitHub Pages archive. The editable NeuroEDX application is the adjacent `../website` project; these are separate publication layers.

**Start with the complete [website project handoff](../website/PROJECT_HANDOFF.md).** It records the current source, deployment, folder roles, editing/publishing workflow, cleanup decisions and recovery package.

## Current archive

- Repository: `https://github.com/canathustra/clinical-neurology-portfolio.git`.
- Base commit: `a4a169c310db494273f017d3705c6d4d77c2615d`.
- Entry: `index.html`; shared styling/behavior: `styles.css`, `script.js`, `assets/`.
- Published collections: NCS technical factors, GBS/AIDP, MÜP ready slides, MÜP analysis, quantal depletion and blink-reflex material.
- The validator checks 117 NCS manifest entries, 44 GBS pages, four additional public adapters and forbidden source-file exclusions. Run `node scripts/validate-neuroedx.mjs` from this folder after changes.
- The 121-slide static MÜP collection is intentionally retained. The current 160-slide Chapter 15 application is a different route in `../website`; age alone does not make this archive obsolete.

## Cleanup record

Thirteen unreferenced PNG copies were byte-identical to their retained `-full.png` versions. Those copies and six unused previous NCS files were recycled. The ignored `_superseded` collection (76 files, including private source material) was removed from the active folder after every file was archived and hash-verified. All six published collections and their active assets remain.

Two historical staging directories remain because their QA scripts use them: `projects/ncs-emg/trace_realism_stage` and `projects/ncs-emg/scale_filter_stage`. The old `PROJECT_BRIEF.md` counts are historical; use the current 117-entry manifest.

Private recovery and itemized receipts are in `../website/00_Project_Package/2026-09-07_cleanup`. Recovery archives and Git history may contain private original sources; they are maintenance packages, not public-site uploads. This cleanup has not been committed, pushed or deployed.
