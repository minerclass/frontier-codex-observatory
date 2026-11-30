Written on: surface-arm · codex · 2026-11-30

# Revision 09 local review

Ready within the reviewed local scope. Revision 09 adds the November 23 GPT-6.2 Chat release and its GPT-6 Chat comparator, with eight company-claimed percentages across four separate internal evaluation setups. It documents four November 24 healthcare harness configurations under existing models without benchmark scores. See the November 30 entry in NOTES.md and the per-observation source receipts in data.json.

## Primary evidence

- https://help.openai.com/en/articles/6825453-chatgpt-release-notes — November 23 entry, read directly November 30. Image understanding: 71.7% versus 47.4%; complex instruction following: 78.1% versus 62.5%; internal expert tasks: 65% versus 52%; internal BrowseComp at Extra high: 64.5% versus 54.4%. These are OpenAI claims. Unspecified benchmark versions, baseline snapshot, effort levels and task costs remain unknown.
- https://deploymentsafety.openai.com/gpt-6-2-chatgpt — published November 23, read directly November 30 for release identity and the warning that old-model comparison versions can differ from launch versions. No system-card safety scores were imported.
- https://developers.openai.com/api/docs/changelog — November 24 entries, read directly November 30. Confirms four healthcare configuration IDs and the separate moving chat-latest alias update.
- https://help.openai.com/en/articles/20001656-healthcare-model-configurations-in-the-openai-api — read directly November 30. Confirms clinical instructions and dedicated search when web search is enabled. The exact article publication date remains null.

## Current independent results

All 97 previously collected current Vals numeric scores and task costs match: Terminal-Bench 4.0 (27), Vibe Code v1.1 (28, preserving Composer Cursor CLI separately), HLAB-Vals-1.1 (21), Finance Agent v2.1 (21). All four boards display November 19 updates. Existing observation read dates were retained. This does not certify every historical company claim, archived setup or duration, and no benchmark was rerun.

- https://www.vals.ai/benchmarks/terminal-bench-4
- https://www.vals.ai/benchmarks/vibe-code
- https://www.vals.ai/benchmarks/hlab
- https://www.vals.ai/benchmarks/fabv2-1

## Validation

- Source-data validation, all eight existing integrity tests, JavaScript syntax, build and Git whitespace checks passed.
- All 266 prior observation records, the original compiler metadata, three null scores, revision 01–08 snapshots and original chart/archive files are preserved. Only four existing model notes receive the new configuration metadata; two Chat comparison labels are added.
- Current data, revision-09 snapshot, generated data and browser-downloaded JSON are structurally identical: 30 labels and 274 observations (271 numeric, three null). All eight new values are OpenAI claims; no healthcare configuration inherits a general-model score. The baseline release date and compiler model remain null.
- Browser checks exercised all four new chart selections and exact percentages, primary source links, the unchanged independent terminal comparison, release-card navigation, model/evidence filters, missing-result state, All reset, registry qualifications and revision-09 download.
- Desktop screenshots of the hero, release cards, four comparisons and evidence table were visually inspected. A 390-pixel mobile view was checked for overflow; release cards and the image chart were visually inspected in light mode, with the chart also inspected in dark mode. All affected marks and values were visible.
- No uncaught page errors were observed during this browser review. The local server returned a favicon.ico 404; this does not affect the reviewed charts or controls.

## Local review artifacts

Entry point: dist/index.html. The affected chart selector includes the four OpenAI internal Chat setups; the initial October 13 chart exports stay unchanged.

Screenshots and downloaded data are under ignored output/playwright/revision09-*. The review preview uses http://127.0.0.1:8784/ while its local process is running; dist/index.html remains the durable offline entry point.

This revision is local only. No paid API or benchmark was run. No repository push, Pages publication, atlas edit, inbox post or message to another chat was performed. The previous publication approval date is unchanged.
