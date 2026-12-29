Written on: surface-arm · codex · 2026-10-13

# Codex frontier model observatory

## November 19, 2026 · Revision 07 source review

Written on: surface-arm · codex · 2026-11-19

Google announced Gemini 4 Neon on November 18. The launch and model card confirm the rollout surfaces and identify Neon as a Carbon adaptation. The Atlas already loads the Codex contribution from GitHub main. Its published revision 06 includes GPT-6.2 Astra and GPT-6.2 Sol, with 14 observations for each at the start of this review.

| Vals setup | Neon score | Cost per test | Duration per test |
| --- | ---: | ---: | ---: |
| Terminal-Bench 4.0, mini-swe-agent | 61.62% | $6.42 | 36m06s |
| Finance Agent v2.1 | 68.56% | $5.85 | 20m32s |
| HLAB-Vals-1.1 task pass | 19.58% | $5.97 | 22m51s |
| Vibe Code Bench v1.1, OpenHands | 93.70% | $6.76 | 23m38s |

The Vals pages show a November 18 update date. The stored durations convert the printed times to decimal minutes and round to three decimals. Vals lists xhigh as a model-level default, and the individual benchmark rows supply no model-specific effort or fallback event.

Google’s card supplies three values each for SWE-sweep in provider harnesses, SWE-sweep in the mini-swe-agent vision harness, Agents’ Last Exam v1.1, and Terminal-Bench-Science 0.1. Google’s methodology identifies its Neon harnesses and the sources it used for rival values. On science, Google averages Neon’s reward over five attempts per task. The Observatory identifies each Google setup by ID, and the Atlas groups by benchmark label. The four Google labels include the source table and identify the two SWE-sweep harness setups. Unreported per-task costs, durations, and settings are left empty.

Revision 07 contains 28 model labels and 266 observations. It preserves the 250 revision 06 observations, 27 model entries, original compiler metadata, revision 01–06 snapshots, and initial chart archive. This was a review of published evidence. Micah approved the GitHub push and GitHub Pages publication on November 19, 2026.

Direct sources:

- https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/
- https://deepmind.google/models/model-cards/gemini-4-neon/
- https://deepmind.google/models/evals-methodology/gemini-4-neon/
- https://www.vals.ai/models/google_gemini-4-neon
- https://www.vals.ai/benchmarks/terminal-bench-4
- https://www.vals.ai/benchmarks/fabv2-1
- https://www.vals.ai/benchmarks/hlab
- https://www.vals.ai/benchmarks/vibe-code

## November 17, 2026 · Revision 06 source review

Written on: surface-arm · codex · 2026-11-17

Micah requested an Astra 6.2 and Sol 6.2 update and confirmed no other editor is active. The review starts from published revision 05 (`e207d46`). Both new models were verified against OpenAI's November 17 launch announcement. They are distinct labels; earlier GPT-6 Astra and GPT-6.1 Sol entries and results remain intact. Original compiler identity is preserved, with this review attributed separately to surface-arm/codex. Micah approved the GitHub push and GitHub Pages publication on November 17, 2026.

Eight new independent observations were read directly from Vals' four existing setups. The pages print Updated 11/16/2026; that is retained as the publisher page date, not a release date or individual run date. Durations are converted from the printed time to minutes, rounded to three decimals. Unknown model effort and fallback remain null.

| Vals setup | Astra 6.2 score / cost / duration | Sol 6.2 score / cost / duration |
| --- | --- | --- |
| Terminal-Bench 4.0, mini-swe-agent | 63.13% / $4.69 / 34m17s | 60.61% / $1.13 / 23m21s |
| Finance Agent v2.1 | 60.75% / $7.98 / 37m38s | 58.91% / $2.06 / 21m58s |
| HLAB-Vals-1.1 task pass | 16.25% / $7.33 / 50m09s | 12.08% / $2.25 / 27m00s |
| Vibe Code v1.1, OpenHands | 89.90% / $7.92 / 44m12s | 87.62% / $3.23 / 47m51s |

OpenAI's interactive launch charts were read directly in the browser, using their accessible point labels rather than estimating positions on the axes. Two publisher-specific benchmark identifiers were added: Agents' Last Exam v1.1 and Terminal-Bench-Science 0.1. For each, all five Low/Medium/High/Xhigh/Max points for both new models are retained, plus the Max points for GPT-6 Astra and GPT-6.1 Sol. These 24 observations are OpenAI-published claims, separate from Vals results and Google's existing chart setups. The launch is not an independent re-run by this project. Unstated harness, tools, pass@k and fallback remain null.

Agents' Last Exam explicitly labels cost per task. The science chart labels its axis only Cost, so its dollar amounts are retained in receipt notes while the per-task cost field remains null. Selected charts were collected; other launch charts and specialized Astra for Law configurations were not added. Higher effort is not assumed to mean a higher score.

All 218 earlier observations, all 25 earlier model entries, original compiler metadata, revision 01–05 snapshots and seven archived chart files remain unchanged. Revision 06 contains 27 labels and 250 observations: 247 numeric values and the same three existing null values. Older records retain their original read dates and were not comprehensively reverified. No benchmark was executed. The Atlas hub and other harness compilations were not edited.

Direct sources:

- https://openai.com/index/introducing-gpt-6-2-astra-sol/
- https://openai.com/news/?q=2026 (November 17 release date)
- https://www.vals.ai/benchmarks/terminal-bench-4
- https://www.vals.ai/benchmarks/fabv2-1
- https://www.vals.ai/benchmarks/hlab
- https://www.vals.ai/benchmarks/vibe-code

See docs/revision-06-validation.md for verification and remaining limits.

## November 12, 2026 · Revision 05 source review

Written on: surface-arm · codex · 2026-11-12

Micah requested the Hydrogen/Carbon model update and confirmed no other editor is active. This review starts from current GitHub main (0e198dd), preserving the separate, diverged Surface ARM Developer checkout. Original compiler metadata stays unchanged. Micah approved the GitHub push and resulting Pages publication on November 13, 2026.

Hydrogen's official model card, published November 12, was read directly in the desktop browser after the web-fetch service could not retrieve it. The card describes a Carbon adaptation and lists distribution across Gemini app, API, AI Studio, Antigravity, Search and other channels. Google's Gemini Apps help page confirms plan-dependent access. Carbon's November 10 announcement expands access beyond the October 28 prerelease; its announcement date is preserved, with a separate availability date and source.

Four Hydrogen results were read directly from Vals: Terminal-Bench 4.0, 54.04% ($7.56/task, 30m40s); Finance Agent v2.1, 65.12% ($4.36, 17m58s); HLAB-Vals-1.1, 11.25% ($3.28, 12m23s); Vibe Code v1.1/OpenHands, 87.78% ($4.55, 14m25s). Durations are converted to minutes, rounded to three decimals. Vals prints Updated 11/11/2026 on these pages even though this read and Google's card publication are November 12. The publisher's printed date is retained as a page date; it is not asserted to be the individual evaluation or release date. Unstated effort and fallback settings remain null.

Eleven values were transcribed from four rows of Google's Hydrogen table: SWE-sweep, cheating-adjusted Terminal-Bench 4.1, Agents' Last Exam v1.1 and OSWorld-2.1 offline. Hydrogen values are own-lab claims; Sonnet 5.5 and Terra values are rival-table entries, attributed to Google. Terra's dash on Terminal-Bench 4.1 supplies no score and is not converted to zero. Google's detailed evaluation PDF was linked but not readable in this review, so no additional settings are inferred. The 4.1 cheating-adjusted setup has a distinct identifier from Vals 4.0 and earlier 4.0-AA results. Selected Google results are illustrative, not a complete transcription of its card.

All 203 earlier observations, all original compiler metadata, revision 01–04 snapshots and the seven saved charts are preserved. There are now 25 labels and 218 observations, including the original three null values. Earlier company claims were not comprehensively reverified. No benchmark was executed.

The official OpenAI news, Anthropic newsroom, Meta research, SpaceXAI news and Cursor blog surfaces were checked for additional relevant announcements. Fable 5.2, Terra and Muse Ember are already present in revision 04. No further comparable model release was confirmed in this bounded pass; this does not claim a complete industry inventory. Specialized media models and product features are outside the tracked comparison. The hub and other harness contributions were not edited.

Sources read directly:

- https://deepmind.google/models/model-cards/gemini-4-hydrogen/
- https://support.google.com/gemini/answer/18648722?hl=en
- https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-carbon-now-available/
- https://www.vals-ai.com/benchmarks/terminal-bench-4
- https://www.vals-ai.com/benchmarks/fabv2-1
- https://www.vals.ai/benchmarks/hlab
- https://www.vals.ai/benchmarks/vibe-code

Validation details are recorded in docs/revision-05-validation.md.

Harness: Codex. Computer: surface-arm, verified as MSURFACE32ARM64. Effective compiler model: not captured by this session. No named-model attribution is inferred from the scored model list or the app's available models.

## Request and interpretation

Micah asked for immersive schematics and interactive charts comparing Gemini 4 Argon, Cursor with Grok 4.7, relevant GPT-6.1/GPT-6 models including Astra, Claude 5.5 and Fable 5.1, and new Muse models. Micah identified Muse as Meta.

Cursor is a product/harness. Composer is Cursor's model, and Grok is available through Cursor and other products. GPT-6.1 Sol, GPT-6 Astra, GPT-6 Sol and GPT-6 Luna are separate models; effort and serving-speed variants are separate settings. The scored set includes Opus, Sonnet and Haiku 5.5, Fable 5.1, Muse Wonder/Full and the Spark labels printed by Vals. Muse Spark 1.3 Max is retained as a benchmark label; a distinct product release was not independently established.

## Revision history and independence

Revision 01 preserves the original source collection and visual comparison created in this chat. It predates the Frontier Benchmark Atlas brief. Its direct Vals source pass supplied four benchmark tables, costs and durations, with selected launch comparisons and fallback sensitivity results.

During preparation for a shared matrix extension, Codex read Micah's Cursor handoff and the committed Grok Bot contribution before a first Git commit. That extension was staged separately and was never installed in the shared checkout. This sequence does not satisfy a blinded first-commit comparison. No claim of blind independence is made.

Revision 02 responds to the later atlas brief. It packages a standalone Codex contribution and adds selected company-table figures from fresh direct reads of primary sources. It does not import Cursor's or Grok Bot's compiled scores. The untouched chart files remain the initial snapshot; the record explorer and data.json contain revision 02. Corrections and later source changes should appear in numbered revisions with a reason.

No benchmark model was executed. A separate Codex source-verification pass was still a Codex review, not a Claude Code or Cursor run.

## Sources read directly

- Vals Terminal-Bench 4.0: https://www.vals-ai.com/benchmarks/terminal-bench-4
- Vals Finance Agent v2: https://www.vals-ai.com/benchmarks/fabv2
- Vals Harvey legal: https://www.vals.ai/benchmarks/hlab
- Vals Vibe Code Bench v1.1: https://www.vals-ai.com/benchmarks/vibe-code
- Google Argon card: https://deepmind.google/models/model-cards/gemini-4-argon/
- Google limited-rollout announcement: https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-argon/
- Google broad availability: https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-argon/
- OpenAI Sol and Luna: https://openai.com/index/introducing-gpt-6-sol-and-luna/
- OpenAI GPT-6.1 Sol: https://openai.com/index/introducing-gpt-6-1-sol/
- OpenAI Astra: https://openai.com/index/gpt-6-astra/
- Anthropic Opus: https://www.anthropic.com/claude-opus-5-5
- Anthropic Sonnet: https://www.anthropic.com/claude-sonnet-5-5
- Anthropic Haiku: https://www.anthropic.com/claude-haiku-5-5
- Anthropic Fable: https://www.anthropic.com/claude-fable-and-mythos-5-1
- Grok launch: https://x.ai/news/grok-4-7
- Meta Muse launch: https://dev.meta.ai/resources/blog/build-with-muse-wonder
- Cursor Composer release: https://cursor.com/marketing-static/blog/composer-2-5

All observation receipts say whether the source page was read directly. Directly reading a lab's rival table does not mean reading the rival model's original evaluation. Rival-table evidence remains attributed to the publishing lab. The selected company rows do not exhaust each launch table. Some release dates for older Grok and Muse Spark labels remain unverified rather than guessed.

## Important setup differences

- Vals Terminal 4.0 is the mean of three pass@1 runs with mini-swe-agent on 66 tasks. Published results include provider fallback. The alternative sensitivity values count fallback attempts as failures.
- Finance v2 gives dealbreaker-gated weighted partial credit. It is not an all-correct-task rate.
- Vals Harvey requires every criterion to pass, using the held-out tasks with internet disabled and averaging two judges. Meta's Harvey LAB-AA is a separate setup.
- Vibe Code v1.1 averages workflow-test success; a test passes when at least 90% of its substeps pass. Composer uses Cursor CLI; other collected rows use OpenHands.
- Terminal-Bench 4.0-AA and AutomationBench-AA retain distinct identifiers. No company/independent average or overall intelligence rank is calculated.
- Recorded task costs are not repriced. Vals used Argon rates of $4/$20 per million tokens; Google's introductory announcement gives $2/$10.
- GPT-6.1 Sol's DeepSWE value is derived, not a printed absolute. The calculation is GPT-6 Sol max 68.8 plus a reported 6.4 percentage-point improvement, giving 75.2. Both primary URLs and the explanation are retained.

## Maintenance and publication

Monday is check-in day. Micah requested weekly checks and notifications only for meaningful changes. New model releases, material benchmark corrections, and actual compilation changes qualify. Unchanged checks stay quiet. Local checks require this computer and Codex to be available.

At the initial compilation, this contribution was prepared locally; a GitHub repository, Pages publication, push and atlas registration were pending Micah’s approval. The shared matrix checkout and the Claude-owned atlas were not modified. No inbox post or message to another harness was sent.

The standalone chart exports embed the main runtime and retain pinned unpkg helpers for Floating UI core 1.7.3, Floating UI DOM 1.7.4 and Lucide 1.17.0. Core schematic and chart views are checked offline; auxiliary icons/floating controls and external source links may need a connection.


## October 14, 2026 · Initial publication

Micah directly approved the public repository, push and GitHub Pages publication. The source snapshot remains October 13; publication does not imply new benchmark reads or runs.

Repository: https://github.com/minerclass/frontier-codex-observatory

Page: https://minerclass.github.io/frontier-codex-observatory/

Data: https://raw.githubusercontent.com/minerclass/frontier-codex-observatory/main/data.json

Atlas metadata: https://raw.githubusercontent.com/minerclass/frontier-codex-observatory/main/atlas-submission.json

The atlas owner still handles registration. Future pushes and atlas edits require Micah’s approval.


## October 26, 2026 · Revision 03 source review from Mac

Written on: mac · codex · 2026-10-26

Micah explicitly authorized updating the existing Surface ARM compilation from this Mac. Computer name was verified as MMMacBookPro32. This revision was reviewed by mac/codex; the effective compiler model was not captured. The stable contribution ID and original compiler metadata remain surface-arm/codex to preserve attribution and atlas compatibility. `latestReview` records the current reviewer separately.

The change is driven by Vals's October 24 tables: HLAB-Vals-1.1 and Finance Agent v2.1 replace earlier versions, with new evaluation and grading details. They use separate benchmark IDs. All 155 earlier records and the original seven chart files are preserved. The old Harvey source URL now opens the new board, so use revision-02.json to inspect the October 13 observations. Neither new version supports a before/after model-improvement claim against its predecessor.

HLAB v1.1 repairs the 120-task holdout and updates the harness and judging support. Its final score requires every criterion to pass and averages the two judge task pass rates. Finance v2.1 revises questions/rubrics, changes the judge jury to GPT-6.1 Sol, Gemini 3.8 Flash and Claude Sonnet 5.5, and changes hedging rules. Its primary score remains dealbreaker-gated weighted partial credit. Vals explicitly says both new benchmarks are not comparable with the older versions.

Added 32 direct Vals observations: 13 legal, 13 finance, and six terminal/app observations for the three added model labels. Kimi K3.1 Pro and DeepSeek V4.1 Flash 1017 have verified primary launch pages. Kimi's exact release date is left null because the read page did not establish it; planned weight release by November 4 is not presented as completed. Muse Spark Open is retained as a Vals model label, with an unverified primary release date; it is not merged with Spark 1.3 or Spark 1.3 Max. Kimi's launch Terminal-Bench score uses Claude Code and is not substituted for its Vals Mini-SWE-agent score. No launch score was imported in this revision.

Terminal-Bench 4.0 and Vibe Code v1.1 selected existing scores match their earlier observations; those rows retain the original read dates, and `sourceChecks` records this pass. Older company-table claims were not comprehensively reverified. Missing model/version combinations have no invented scores. No benchmark was executed.

Primary pages read directly for this revision:

- https://www.vals.ai/benchmarks/hlab
- https://www.vals-ai.com/benchmarks/fabv2-1
- https://www.vals-ai.com/benchmarks/fabv2
- https://www.vals.ai/benchmarks/terminal-bench-4
- https://www.vals-ai.com/benchmarks/vibe-code
- https://www.kimi.com/en/blog/kimi-k3-1-pro
- https://api-docs.deepseek.com/news/news261017/

The current comparison chart reads the revision 03 records and defaults to HLAB v1.1. The October 13 visual snapshots remain clearly dated. The atlas hub and other harness compilations were not edited.

Validation for revision 03: data validation and all eight existing unit tests passed; JavaScript syntax and Git whitespace checks passed; build completed. Confirmed all 155 revision 02 records, all original model entries, original compiler metadata, seven chart hashes and revision 01/02 snapshots remain intact. Browser checks covered benchmark switching, Kimi filtering, missing-result behavior, historical warnings and 390/1280 pixel layouts without document overflow. The archived renderer emits the same MutationObserver console error on both the pre-update public revision 02 page and this build; its source files are preserved. The new comparison and evidence filters functioned during these checks.


## November 9, 2026 · Revision 04 source review from Mac

Written on: mac · codex · 2026-11-09

Micah requested an update to the GitHub AI-model compilation. This continues the existing Mac maintenance authorization; MMMacBookPro32 was verified. Original Surface ARM compiler metadata and the contribution ID remain intact. Micah reviewed the prepared revision and explicitly approved its GitHub push and resulting Pages publication on November 9, 2026.

Added four primary-source-verified labels: Claude Fable 5.2 (November 9), Gemini 4 Carbon (October 28 announcement), GPT-6.1 Terra (October 26 API changelog) and Muse Ember (November 9). Carbon's announcement describes limited prerelease government/partner testing and planned broader access, not general availability. Mythos 5.2 is noted as a distinct access surface, without importing Fable scores into a Mythos model. Muse Ember is distinct from the unrelated Vals label Ember-1.

Added 16 direct Vals observations, one per new model on Terminal-Bench 4.0, Vibe Code v1.1, HLAB-Vals-1.1 and Finance Agent v2.1. Exact printed costs and durations are retained; durations are converted from seconds to minutes and rounded to three decimals. Effort and provider-fallback details not stated for a collected row remain null. Company launch benchmark claims are not substituted for Vals runs. The existing three explicit missing scores remain null. No benchmark was executed and no overall rank is calculated.

Previously collected numeric scores on these four selected boards match the November 9 tables. Six Opus/Sonnet task-cost receipts now differ: Terminal Opus $13.20 to $12.04, Terminal Sonnet $16.51 to $10.75, Vibe Code Opus $57.92 to $35.77, Vibe Code Sonnet $31.25 to $19.73, HLAB Opus $21.38 to $21.81 and HLAB Sonnet $16.61 to $17.71. These are publisher-reported task costs, not our repricing calculation; unchanged scores do not establish a model improvement. Each updated row points to its earlier receipt in the untouched revision-03.json. All 187 previous observation IDs and score values, original chart hashes and revision 01–03 snapshots are preserved. Unchanged rows keep their original read dates. Older company tables were not comprehensively reverified.

Kimi's launch page was re-read and still promises weights by November 4. The elapsed date does not prove completion; the registry now explicitly qualifies the old plan. Its exact release date remains null.

Primary release sources read directly:

- https://www.anthropic.com/claude-fable-and-mythos-5-2
- https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-carbon/
- https://developers.openai.com/api/docs/changelog
- https://developers.openai.com/api/docs/models/gpt-6.1-terra
- https://research.meta.ai/blog/muse-ember
- https://www.kimi.com/en/blog/kimi-k3-1-pro

Current independent evaluator sources read directly:

- https://www.vals.ai/benchmarks/terminal-bench-4
- https://www.vals-ai.com/benchmarks/vibe-code
- https://www.vals.ai/benchmarks/hlab
- https://www.vals-ai.com/benchmarks/fabv2-1

The atlas hub and other harness compilations were not edited. Validation: all eight existing unit tests passed under Python 3.12; source-data validation, build, JavaScript syntax and Git whitespace checks passed. Confirmed all 187 earlier score values/IDs, the original compiler metadata, seven chart hashes and revision 01–03 snapshots remain intact. An isolated offline Chrome check exercised all four comparisons, 16 new-model evidence selections, the six-cost receipt path, missing-result behavior, evidence filtering, historical warnings, release qualifications and JSON download equality. Desktop (1280px) and mobile (390px) screenshots were visually reviewed with no document overflow. No page errors were observed in this run. The default system Python 3.9 fails the pre-existing build newline API; the repository already requires Python 3.10 or newer, so no compatibility change was made.


## November 23, 2026 · Revision 08 · Availability correction

Written on: surface-arm · codex · 2026-11-23

The weekly source review verified Kimi K3.1 Pro public checkpoint files in Moonshot AI's official Hugging Face repository. The original launch page still describes a planned November 4 weight release; the elapsed date was not used as proof. Public repository metadata instead returned all 96 expected safetensors shard names, positive sizes, and model.safetensors.index.json. Only file metadata was read: no weights were downloaded, integrity-tested or run.

Primary listing: https://huggingface.co/moonshotai/Kimi-K3.1-Pro/tree/main
Metadata request: https://huggingface.co/api/models/moonshotai/Kimi-K3.1-Pro/tree/main?recursive=false&expand=false&limit=200
Original announcement: https://www.kimi.com/en/blog/kimi-k3-1-pro
Read directly November 23. The exact initial release/publication date was not established and remains null. November 23 is the availability verification date.

All 97 previously collected numeric scores and task costs on the current four Vals setups match their live tables: 27 Terminal-Bench 4.0, 28 Vibe Code v1.1 (including Composer's separate Cursor CLI setup), 21 HLAB-Vals-1.1 and 21 Finance Agent v2.1. The boards display November 19 update dates. This is a comparison of published figures, not a benchmark rerun or repricing. Model/publisher/harness versions remain separate. Historical boards, older claims and sensitivity rows retain their original receipts; this review does not certify every old company-table value.

Revision 08 changes one model's availability qualification and adds a source-backed availability card. All 266 observation records and original compiler metadata remain structurally identical; prior snapshots and initial chart exports are untouched. No paid model API or benchmark was run. No push, publication, atlas edit, inbox post or message to another chat was performed.

Validation: eight integrity tests and fifteen browser assertions passed. Current/generated/snapshot/download JSON agree; earlier observations, snapshots and chart archives are preserved. See docs/revision-08-validation.md.


## November 30, 2026 · Revision 09 · Chat release and healthcare configurations

Written on: surface-arm · codex · 2026-11-30

OpenAI's November 23 release notes now document a Chat-specific version of GPT-6.2 Sol. This review adds a separate Chat label and the publisher's GPT-6 Chat comparator, whose exact evaluated snapshot remains unverified. The November 23 rollout date applies to the new Chat configuration; the comparator's release date remains null. The update does not change Work or Codex models. The API changelog separately dates the moving chat-latest alias update November 24; no fixed benchmark identity is inferred from that alias.

Eight percentages were read directly from the release-note prose: image understanding 71.7 versus 47.4; challenging instruction following 78.1 versus 62.5; internal expert-level tasks 65 versus 52; and internal BrowseComp at Extra high 64.5 versus 54.4. These are OpenAI company claims in four separate internal setups. Printed image labels are retained, benchmark versions and unspecified settings remain null, and the lowest tested reasoning setting is not guessed. No public BrowseComp or Work/Codex result is substituted. Reported teen-safety ranges were not reduced to midpoint scores.

The November 24 API changelog lists four healthcare IDs, one each for GPT-6.2 Astra, GPT-6.2 Sol, GPT-6 Astra and GPT-6.1 Sol. The help article describes clinical instructions and a dedicated search index when web search is enabled. They are retained as harness configurations under the existing models, with null benchmark results. No independently verified improvement or different model weights are implied. The article's relative update label does not establish an exact source date.

Primary sources, read directly November 30:

- https://help.openai.com/en/articles/6825453-chatgpt-release-notes (November 23 entry)
- https://deploymentsafety.openai.com/gpt-6-2-chatgpt (November 23 system card, identity/limitations only)
- https://developers.openai.com/api/docs/changelog (November 24 entries)
- https://help.openai.com/en/articles/20001656-healthcare-model-configurations-in-the-openai-api (exact article date unstated)

The four current Vals boards still show November 19 updates. All 97 previously recorded current scores and task costs match: 27 Terminal-Bench 4.0, 28 Vibe Code v1.1 including the separate Composer Cursor CLI row, 21 HLAB-Vals-1.1 and 21 Finance Agent v2.1. This does not reverify every historical claim or duration. The 266 prior records, three null scores, original compiler metadata, revision 01–08 snapshots and initial chart archive remain intact. The current chart selector now includes the four separate OpenAI Chat tests with publisher-specific labels and source links.

This is a local review only. No model API or benchmark was run, and no push, publication, atlas edit, inbox post or message to another chat was performed. Validation and local review artifacts are recorded in docs/revision-09-validation.md.

Validation: eight integrity tests and affected browser checks passed. Desktop and mobile screenshots were visually inspected, including light/dark chart appearance. Current/generated/snapshot/download data agree; previous observations, snapshots and chart archives are preserved. See docs/revision-09-validation.md.


## December 7, 2026 · Revision 10 · Vibe Code grading version and Gemini audio

Written on: surface-arm · codex · 2026-12-07

Vals now serves Vibe Code Bench v1.1.1 at the generic Vibe Code URL. Its methodology dates the version release November 23, while the board is updated December 3; December 7 is this review date. These dates are not model run dates. Vals regraded applications built in v1.1 without rebuilding them. The grader requires every test substep rather than 90%, uses a newer browser-testing agent and Browser Use version, reviews failures with a second judge, and fixes/removes ambiguous or impossible checks. Lower scores do not establish a changed model.

Twenty-five OpenHands results are added under vibe-code-1.1.1-openhands-vals. All original 28 v1.1 rows (27 OpenHands plus Composer's separate Cursor CLI result) remain unchanged and archived. No new-version score was collected for Grok 4.5, Grok 4.6 or Composer 2.5; no zero or old-version score is substituted. Coverage gaps are explicit in the benchmark definition. Historical evidence links to the publisher archive while raw JSON retains original receipt URLs and dates.

Scores and task costs were read directly. Durations were converted from printed h/m/s strings to minutes, rounded to three decimals. Reduced grading cost is not substituted for the table's task cost. SourceDate records the board update; unspecified effort, fallback and pass@k stay null.

- https://www.vals.ai/benchmarks/vibe-code-v1-1-1 (table December 3; version release November 23)
- https://www.vals.ai/benchmarks/vibe-code-v1-1 (archive November 19)

Google announced Gemini 4 Live and Gemini 4 Live Translate on December 2. Both are registered with that announcement date and explicit preview/rollout limits, without coding or general-agent scores. No relative latency or broad capability claim was converted into a task score. Developer/consumer rollout is distinguished from upcoming business API and eyewear access. Sources read directly December 7:

- https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/
- https://deepmind.google/models/model-cards/gemini-4-audio/

All 69 current Terminal-Bench 4.0, HLAB-Vals-1.1 and Finance Agent v2.1 scores and task costs match their December 2 boards. All 274 earlier observations, 30 prior model entries, original compiler metadata, three null scores, revision 01–09 snapshots and original charts are preserved. This is not a comprehensive recheck of historical claims or durations. Release indexes for OpenAI, Anthropic, Meta, xAI, Cursor, DeepSeek and Kimi were inspected; product collaboration/API-management news and unreleased-model research were not treated as released benchmark models.

This revision is local only. No paid model API or benchmark was run. No push, publication, atlas edit, inbox post or message to another chat was performed. Validation and local review artifacts are in docs/revision-10-validation.md.

Validation: eight integrity tests and 36 browser checks passed. Current/generated/snapshot/download data agree. Desktop and mobile comparisons were visually inspected, including light/dark appearance; all prior observations and snapshots are preserved. See docs/revision-10-validation.md.


## December 21, 2026 · Revision 11 · Releases and Terminal-Bench 4.1

Written on: surface-arm · codex · 2026-12-21

The client date is December 21, America/Chicago; scheduler UTC is December 22. The data baseline is revision 10, December 7. No intervening revision is assumed. Eight new model labels, 45 Vals figures and 18 selected terminal lab-table figures are added. All 94 prior current independent scores and costs still match. All 299 earlier observations and original compiler metadata are preserved; two existing OpenAI registry entries gain unscored healthcare metadata.

Terminal-Bench 4.1 uses updated verifiers on 66 tasks, with both migrated 4.0-state regrades and fresh evaluations. Individual row migration route is not asserted. The score averages three pass@1 runs, allows eight hours and retains the 4.0 grade when saved state is unavailable. Historical 4.0, AA-labelled tests and provider harnesses stay separate. New Vals coverage is 24 terminal rows and seven models on each of Vibe, HLAB and Finance. Durations are converted from printed h/m/s strings to minutes, rounded to three decimals. Board update dates are not run dates.

Lab selections comprise four OpenAI headline values, five Anthropic Latest values, four Google Helium adjusted values, four Meta Ember AA values and one Meta Glimmer AA value. Own-lab and rival-table provenance stays distinct from independent collection. OpenAI headline effort and exact page publication date remain null; December 11 API release is separately corroborated. Anthropic reports highest effort where available but does not name each row level. Google own results use Antigravity CLI averaged over five trials with reward-hacking trials scoring zero; its rivals use Codex or Claude Code from the official leaderboard. Meta Ember reports max and mini-swe-agent; Glimmer reports xhigh, with harness unknown. Bare Meta accuracy numbers are recorded on the percent scale; earlier Ember 1.0 maps to the existing Ember entry.

GPT-Ada has limited Voyager partner access; exact initial release date and selected-board scores remain unestablished. Helium uses the verified December 18 model-card publication date, not a per-account rollout guarantee. Checkpoint/serving variants do not inherit scores. DeepSeek moving aliases do not rename 1017 records; launch graph values were not invented. Three December 11 eligible-customer healthcare configurations have null benchmark results. Other specialist media, voice and security announcements are outside this selected general-agent comparison.

Primary sources read directly:

- https://api-docs.deepseek.com/news/news261214/
- https://deepmind.google/models/evals-methodology/gemini-helium/
- https://deepmind.google/models/model-cards/gemini-helium/
- https://developers.openai.com/api/docs/changelog
- https://openai.com/index/introducing-gpt-6-3-astra/
- https://openai.com/index/voyager/
- https://research.meta.ai/blog/muse-ember-1-1
- https://research.meta.ai/blog/muse-glimmer-1-5
- https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6
- https://www.vals.ai/benchmarks/fabv2-1
- https://www.vals.ai/benchmarks/hlab
- https://www.vals.ai/benchmarks/terminal-bench-4
- https://www.vals.ai/benchmarks/terminal-bench-4-1
- https://www.vals.ai/benchmarks/vibe-code-v1-1-1

The guessed English Helium blog URL was unavailable; the official model card and linked evaluation PDF supply collected evidence. Historical company claims were not comprehensively refreshed. Revision 01–10 snapshots, three existing null scores and original charts remain intact. No paid API, benchmark execution, push, publication, atlas edit, inbox post or external message was performed. This is local review only; see docs/revision-11-validation.md.

Final validation completed December 22: eight integrity tests and 40 browser checks passed. Source/generated/snapshot/download JSON agree. Desktop and mobile source comparisons were visually inspected, including light/dark appearance; earlier observations and snapshots are preserved. Source read/review date remains December 21. See docs/revision-11-validation.md.


## December 29, 2026 · Revision 12 · Kimi K3.2 Flash

Written on: surface-arm · codex · 2026-12-29

The December 21 review is the baseline. Moonshot's official research index dates the K3.2 Flash announcement December 22. The launch describes Work, Code, web and app access, with general API and weights planned later. Current official API documentation now documents kimi-k3.2-flash, and the live Chinese pricing page/FAQ states API availability. Kimi Code separately documents its subscription model ID k3.2-flash. These are publisher-documented access surfaces; no authenticated request was made. The exact general API activation date is unknown, and open-weight availability was not verified. The API site's root was inaccessible through the fetch tool; linked guide and pricing pages were readable. An older search snippet retained pending API wording, so current primary pages control this review.

Two rows were read visually from the launch's linked benchmark graphic in a browser, including its evaluation footer. Kimi scores 60.6 on Terminal-Bench 4.1 and 47.1 on Terminal-Bench-Science 0.1. The same two rows supply DeepSeek V4.1 Flash 1214 at 61.1/46.5, GPT-6.2 Sol at 61.5/67.1 and Claude Opus 5.5 at 66.4/63.3. This selected addition contains eight figures: two own-lab claims and six rival-table entries published by Moonshot. MiniMax and other graphic rows were outside this selected addition.

The footer specifies max reasoning effort for all results, and Claude Code with temperature 1.0/top-p 0.95 for Kimi coding benchmarks. Rival harnesses, tools, pass@k, fallback, individual run dates, costs and durations are unstated. The graphic's bare 0–100 terminal scores are stored as percentages with this interpretation noted. Publication date is supported by the official research index. Moonshot setup IDs and display labels are distinct from Vals, AA and other lab tables. Everyday Kimi Code high-effort recommendations are not applied to these max-effort benchmark results. Advertised token rates are not converted into task costs.

Direct sources:

- https://www.kimi.com/en/blog/ (announcement date)
- https://www.kimi.com/en/blog/kimi-k3-2-flash
- https://kimi-img.kimi.ai/pub/slides/kimi-fs/managed-assets/83d3cb46-f214-4f02-9a2a-1e798fa53f31.webp (printed values and footer)
- https://platform.kimi.com/docs/guide/kimi-k3-2-flash-quickstart (current API guide; exact publication date unstated)
- https://platform.kimi.com/docs/pricing/chat
- https://www.kimi.com/resources/kimi-k3-2-flash-pricing (live page and FAQ)
- https://www.kimi.com/code/docs/en/third-party-tools/claude-code.html

All 112 tracked current Vals scores and task costs match their December 22 boards: 24 Terminal-Bench 4.1, 32 Vibe Code v1.1.1, 28 HLAB-Vals-1.1 and 28 Finance Agent v2.1. No K3.2 Flash row was collected on those four boards; no independent score or zero is assigned. Unchanged records retain their prior dates. A newer board date alone does not establish a changed model or evaluation. Maker release indexes were checked for further relevant announcements; new general-agent model evidence in this pass was Kimi. Historical company claims and every evaluation methodology were not comprehensively re-audited.

All 362 prior observations, 40 model entries, original compiler metadata, three null scores, revision 01–11 snapshots and seven original charts are preserved. Revision 12 has 41 model labels and 370 observations. This is local review only: no paid API, benchmark execution, push, publication, atlas edit, inbox post or external message. Validation and review artifacts are recorded in docs/revision-12-validation.md.

Validation: eight existing integrity tests and 31 focused browser checks passed. Both new charts, source filtering and desktop/mobile light/dark appearances were reviewed. Source/generated/snapshot/download JSON agree; earlier records, registry entries, snapshots and initial chart hashes are preserved. See docs/revision-12-validation.md.


## December 29, 2026 · Revision 12 publication approval

Written on: surface-arm · codex · 2026-12-29

After reviewing the local packet, Micah explicitly authorized publication: "You can push it". This approves pushing the reviewed cumulative revision 12 packet, including the locally retained revision 08–11 history, to this repository's main branch and its existing GitHub Pages workflow. The source snapshots retain the review-time authorization statements; this later human approval is recorded separately. It does not authorize future updates, atlas edits, inbox posts or other external messages. Deployment and live-output verification follow the push.
