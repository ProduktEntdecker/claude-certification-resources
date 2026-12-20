# Provenance of questions.json

How the shared question file was assembled from the author's private practice simulator, which items were left out, and why.

Generated 2026-09-14. Updated 2026-12-20 for version 1.1.0 of questions.json (see [Changes in version 1.1.0](#changes-in-version-110-2026-12-20)); the sections below up to "Dropped items" describe the original 1.0.0 file with 170 items.

## Counts

| Stage | Items |
|---|---:|
| Found in the author's private practice simulator | 269 |
| of which CCAR-F practice items | 186 |
| of which items from a third-party CCAR-P practice set | 83 |
| Excluded as third-party | 83 |
| Excluded because the origin could not be verified | 13 |
| Dropped by overlap check against official sample questions | 3 |
| **Final, in questions.json** | **170** |

Check: 269 - 83 - 13 - 3 = 170.

## Sources inspected

- The author's private question banks and their change history.
- The official exam guides for Claude Certified Architect: Foundations (CCAR-F), Claude Certified Architect: Professional (CCAR-P) and Claude Certified Associate: Foundations (CCAO-F), which contain the official sample questions. Links and retrieval date: [README, section 7](../README.md#7-sources).
- Nothing from private notes, training logs, participant data or course material is included in the output.

## Method

### 1. Authorship filter

- Third-party: the 83 items of a third-party CCAR-P practice set are excluded. They were kept in the private simulator with attribution and are not the author's work.
- Origin not verifiable: 13 items whose creation could not be traced to the author's own study notes are excluded (when in doubt, exclude).
- Kept: all other CCAR-F items. The author's records describe them as original questions written from his own study notes; they were drafted with an AI coding assistant and reviewed by the author.

### 2. Overlap check against official sample questions

- Text extraction with `pdftotext -layout`; page headers stripped.
- Official sample items: 18 (CCAR-F guide section 9: 12 questions; CCAR-P guide section 8: 3; CCAO-F guide section 8: 3), each split into full stem, scenario part, question sentence, options, and rationale.
- Normalization: lower case, punctuation removed, token sets.
- Automatic flags (threshold 0.6, token Jaccard), computed for all 186 x 18 = 3,348 pairs: trainer question, scenario, or scenario plus question vs the official full stem; trainer question vs the official question sentence; trainer scenario vs the official scenario part; identical normalized option set, or two or more options with Jaccard >= 0.6 against options of the same official item.
- Secondary signals for manual review: stop-word-free content overlap and containment, explanation vs official rationale, and the longest shared run of tokens (reported at 6 or more).
- Manual review: every automatically flagged pair, every pair with a shared run of 6 or more tokens, and the six most similar trainer items for each official item.
- Safety net: the same metrics against the 83 third-party CCAR-P items.

### 3. Results of the overlap check

- 27 automatic flags. 25 of them pair different trainer items with CCAO-F sample 3 only because both use a boilerplate question sentence ('What is the most appropriate action?' vs '... fix?', '... remediation?'); content overlap <= 0.10, best option Jaccard <= 0.29, no shared phrase beyond the question frame. Reviewed, kept.
- The remaining 2 flags (d3-mc-036 vs Q10, d2-mc-001 vs Q2) were confirmed as near-verbatim and dropped. Manual review of the top candidates added d3-mc-016 (option set paraphrasing Q6). Total dropped: 3.
- Shared runs of 6 or more tokens: 10 pairs. Besides the dropped items and d1-mc-037 (already excluded as unclear), they are generic phrases (e.g. 'model with a larger context window', 'the result to stdout and exits').
- After the drops, no item in the output copies or paraphrases an official option set, and no official sample question text is included.
- Third-party safety net: 27 flags against the CCAR-P set, all boilerplate question sentences such as 'What is the most appropriate next step?' (content overlap <= 0.11, best option Jaccard <= 0.29). No substantive overlap.

Items reviewed manually and kept (closest official sample, same topic but original scenario, options, and wording):

| Item | Closest official sample | Signals | Decision |
|---|---|---|---|
| d1-mc-010 | CCAR-F guide Q1 | content 0.10, best option 0.26, no shared run >= 6 | Same principle (enforce critical rules in code, not in the prompt), different scenario (refund cap with manager approval) and different options. Kept. |
| d3-mc-005 | CCAR-F guide Q4 | content 0.11, best option 0.24, no shared run >= 6 | Same topic (project-scoped commands in .claude/commands/), different scenario (release workflow) and options. Kept. |
| d1-mc-006 | CCAR-F guide Q8 | content 0.07, best option 0.23, no shared run >= 6 | Same topic (structured error back to the coordinator), different failure (rate limit) and options. Kept. |
| d4-mc-016 | CCAR-F guide Q11 | content 0.15, best option 0.12, shared run 6 ('to the Message Batches API for') | Different trade-off (multi-turn tool loop vs single-shot job). Shared run is a generic phrase. Kept. |
| d3-mc-037 | CCAR-F guide Q10 | content 0.05, best option 0.14, shared run 6 ('the result to stdout and exits') | Asks what -p does, not how to fix a hanging CI job; different options. Written in the same step as dropped d3-mc-036. Kept. |
| d3-mc-038 | CCAR-F guide Q10 | no flag, no shared run >= 6 | Covers --output-format json and --json-schema, which Q10 does not. Kept. |
| d5-mc-001, d5-mc-007, d5-mc-020 | CCAR-F guide Q12 | content <= 0.10, shared run 6 ('model with a larger context window') | Different topics (case facts, scratchpad files). Shared run is a common distractor phrase. Kept. |
| d2-mc-009 | CCAR-P guide Sample 1 | content 0.02, best option 0.29, no shared run >= 6 | Same principle (least privilege), different scenario (synthesis subagent with 22 tools) and options. Kept. |
| d4-mc-007 | CCAO-F guide Sample 3 | shared run 6 ('data what is the most appropriate') | Boilerplate question frame only. Kept. |
| 25 items (d1-mc-005, d1-mc-013, d1-mc-025, d1-mc-030, d1-mc-031, d1-mc-032, d2-mc-005, d2-mc-009, d2-mc-022, d2-mc-023, d2-mc-030, d3-mc-026, d3-mc-030, d3-mc-031, d3-mc-032, d4-mc-003, d4-mc-013, d4-mc-027, d4-mc-028, d4-mc-029, d4-mc-030, d5-mc-004, d5-mc-006, d5-mc-017, d5-mc-019) | CCAO-F guide Sample 3 | question sentence Jaccard 0.62 to 0.86 on a boilerplate frame; content <= 0.10 | False positives on 'What is the most appropriate ...?'. Kept. |

### 4. Editorial changes

- Em-dash characters (U+2014) replaced in 29 of 170 items (47 fields): a pair inside one sentence became parentheses, a single dash became a colon, a semicolon, or a comma. No other wording was changed; the validation script compares every field with the source after ignoring these punctuation marks.
- Correct answers, option keys, and option order are identical to the source.
- Typo scan: automated doubled-word and whitespace scan found nothing to fix.
- Added metadata: `domain` uses the author's domain names; `tags` carry the task number and task name from the author's simulator, the anti-pattern name where the source has one, and the answer format; `difficulty` is a coarse heuristic (multiple-response items `hard`, single-choice items `medium`), not a calibrated rating.

### 5. Residual risks

- For 13 items the origin could not be verified, so they were excluded rather than compared. The kept items carry no per-item source note; the author's records describe them as original.
- Community practice exams that the repo only links to (not vendored) could not be compared.
- The overlap check is lexical. A question with the same concept but different wording is caught only by manual review of the top candidates, which covered 6 items per official sample plus all flags.
- difficulty is a heuristic, not a calibrated rating.

## Dropped items

| Item | Category | Reason |
|---|---|---|
| d2-mc-001 | overlap check | Question sentence near-verbatim to CCAR-F guide sample Q2 (Jaccard 0.64, shared phrase 'first step to improve tool selection'), testing the same concept with the same distractor families (pre-routing classifier, merging the tools). Dropped after manual review. |
| d3-mc-016 | overlap check | Option set is a close paraphrase of CCAR-F guide sample Q6: all four options map one to one in the same order with the same correct key, an 8-token verbatim phrase ('relying on Claude to infer which section applies'), and the same 'most maintainable' question. Dropped after manual review (best single-option Jaccard 0.5, below the automatic threshold). |
| d3-mc-036 | overlap check | Near-verbatim to CCAR-F guide sample Q10: 30-token verbatim run, question sentence Jaccard 0.73, all four options Jaccard >= 0.6 (same prompt text and the same three distractors). |
| d1-mc-037 | origin not verifiable | Origin could not be traced to the author's own study notes; excluded. It also shares a 9-token phrase and its key option with CCAR-F guide sample Q1. |
| d2-mc-032 | origin not verifiable | Origin could not be traced to the author's own study notes; excluded. |
| d2-mc-033 | origin not verifiable | Origin could not be traced to the author's own study notes; excluded. |
| d2-mc-034 | origin not verifiable | Origin could not be traced to the author's own study notes; excluded. |
| d3-mc-039 | origin not verifiable | Origin could not be traced to the author's own study notes; excluded. |
| d3-mc-040 | origin not verifiable | Origin could not be traced to the author's own study notes; excluded. |
| d3-mc-041 | origin not verifiable | Origin could not be traced to the author's own study notes; excluded. |
| d4-mc-032 | origin not verifiable | Origin could not be traced to the author's own study notes; excluded. |
| d4-mc-033 | origin not verifiable | Origin could not be traced to the author's own study notes; excluded. |
| d4-mc-034 | origin not verifiable | Origin could not be traced to the author's own study notes; excluded. |
| d5-mc-027 | origin not verifiable | Origin could not be traced to the author's own study notes; excluded. |
| d5-mc-028 | origin not verifiable | Origin could not be traced to the author's own study notes; excluded. |
| d5-mc-029 | origin not verifiable | Origin could not be traced to the author's own study notes; excluded. |
| 83 items (p-d1-q01 to p-d7-q04) | third-party | Third-party CCAR-P practice set, not the author's work. |

## Changes in version 1.1.0 (2026-12-20)

Reason: CCAR-F exam guide version 1.2 (effective December 2026, link and retrieval date in [README, section 2](../README.md#2-the-five-certifications)) switches the exam to multiple choice only and adds content to tasks 3.1, 3.6 and 5.1. Tracked in issue #16.

### Counts

| Change | Items |
|---|---:|
| Items in version 1.0.0 | 170 |
| Multiple-response items replaced by single-choice rewrites (one for one) | 10 |
| New single-choice items | 11 |
| **Items in version 1.1.0** | **181** |

Check: 170 - 10 + 10 + 11 = 181. Single choice: 180. Multiple response: 1 (d4-mr-002, kept but set aside, see below).

### Authorship

The 11 new items and the 10 rewrites were drafted with an AI coding assistant from the author's proposal list and approved by the author before they were added, the same way as the original items. They are original wording; no text was taken from any exam guide or third-party question set.

### Overlap check for the 21 new and rewritten items

- Compared against all official sample questions in the current guides: CCAR-F 1.2 and 1.0 (12 each), CCAR-P 1.1, CCAO-F 1.1, CCDV-F 1.1 and CCDV-P 1.0 (36 samples in total), same token metrics as in section 2 of the method.
- Highest token Jaccard of any item against any sample: 0.16 (d3-mc-047 vs CCAR-F 1.2 Q4). No item has a shared run of 6 or more tokens, except d5-mc-030 with the generic distractor phrase 'model with a larger context window' (CCAR-F 1.2 Q12), already reviewed as generic in section 3.
- Written to avoid the topics of two official samples on purpose: path-specific rules (d3-mc-048 asks why a glob does not match, not which mechanism to choose) and multi-pass review (d4-mc-035 is about an independent reviewer instance, not about splitting a large review). d2-mc-036 asks about parameter accuracy, not the first step to improve tool selection (compare dropped item d2-mc-001).
- Facts about CLI flags and REVIEW.md checked against https://code.claude.com/docs/en/cli-reference and https://code.claude.com/docs/en/code-review-customize (18 December 2026).

### New items

| Item | Task (guide 1.2) | Topic |
|---|---|---|
| d3-mc-042 | 3.1 | CLAUDE.md vs permission rule vs hook (preference, prohibition, every-time action) |
| d3-mc-043 | 3.1 | Deny permission rule instead of a CLAUDE.md prohibition |
| d3-mc-044 | 3.1 | Hook vs permission rule for an action after every edit |
| d3-mc-045 | 3.6 | --max-turns and --max-budget-usd for unattended runs |
| d3-mc-046 | 3.6 | --append-system-prompt vs --system-prompt |
| d3-mc-047 | 3.6 | REVIEW.md for review-only instructions |
| d3-mc-048 | 3.3 | Path-scoped rule glob that does not match nested files |
| d3-mc-049 | 3.5 | Interview pattern before implementation |
| d3-mc-050 | 3.5 | Concrete input/output examples when prose fails |
| d4-mc-035 | 4.6 | Independent review instance |
| d5-mc-030 | 5.1 | Case-facts block, sliding window, fewer tool definitions |

### Multiple-response items replaced

Each rewrite keeps the scenario and the first correct option as the only correct answer; the second correct option was replaced by a new distractor, and the explanation was adjusted. The old ids are retired.

| Old id | New id | Task |
|---|---|---|
| d1-mr-001 | d1-mc-038 | 1.1 |
| d1-mr-002 | d1-mc-039 | 1.6 (was 1.4) |
| d2-mr-001 | d2-mc-035 | 2.4 |
| d2-mr-002 | d2-mc-036 | 2.1 (rewritten around parameter accuracy) |
| d3-mr-001 | d3-mc-051 | 3.1 (was 3.2) |
| d3-mr-002 | d3-mc-052 | 3.1 (was 3.4) |
| d3-mr-003 | d3-mc-053 | 3.2 (was 3.3) |
| d4-mr-001 | d4-mc-036 | 4.3 (was 4.2) |
| d5-mr-001 | d5-mc-031 | 5.4 (was 5.1) |
| d5-mr-002 | d5-mc-032 | 5.6 (was 5.4) |

### Set aside, not deleted

d4-mr-002 (silent prompt-cache invalidators) and d4-mc-029 (ordering a prompt for cache hits) test prompt caching details, which the CCAR-F guide lists as out of scope ("beyond knowing it exists"). Both stay in the file, carry the tag 'out of scope: prompt caching details (CCAR-F guide 1.2)' instead of a task tag, and d4-mr-002 stays a multiple-response item.

### Review fixes before merge

- d3-mc-048: option B now proposes "tests/**/*.ts" together with "**/*.test.ts", and the explanation says why. The first draft suggested only "**/*.test.ts", which would have stopped covering tests/cart.ts from the scenario (found in the automated pull request review).
- Retired ids (the ten multiple-response items above): trainer/index.html now drops retired questions from an unfinished saved mock exam instead of discarding the whole exam, so returning learners can still resume and submit it.
- Out-of-scope items (d4-mr-002, d4-mc-029): trainer/index.html now leaves items whose tags start with "out of scope" out of mock exam draws, so a mock never contains the multiple-response item or prompt caching details. Both stay available in practice mode. A saved unfinished mock drops them on resume as well.
- d4-mc-036: option A is now JSON outputs (output_config.format), the response-level part of structured outputs. The first draft named strict: true alone, which validates tool inputs but does not stop a prose answer; forced tool_choice was considered but has model and thinking-mode restrictions.
- d3-mc-053: option A now uses disallowed-tools listing every available write-capable tool (for example Edit, Write, NotebookEdit, Bash, write-capable MCP tools) instead of a read-only allowed-tools list, because allowed-tools only pre-approves tools and does not block others.
- d2-mc-036: the explanation now says an enum guides Claude, and strict tool use or application validation guarantees valid values.
- d5-mc-032: option A now includes flagging uncited claims, because enabling citations does not force every sentence to carry one.
- d3-mc-052 (explanation only): now says command hooks run outside the model's context, and prompt and agent hooks call a model as a separate evaluation, so the statement no longer implies all hooks are shell commands.
- d2-mc-035 (explanation only): the note now says the MCP specification of 2026-07-28 is released (not a release candidate) and deprecates roots and sampling. The unsourced claim about which MCP revision the exam uses was removed.
- README: the public Claude Academy sentence now says many courses (not all) end with a quiz and a certificate of completion.

Technical sources for items that state product behavior (retrieved 2026-12-20):

| Item | Claim | Source |
|---|---|---|
| d3-mc-048 | paths frontmatter in .claude/rules takes a list of globs; tests/*.ts matches only files directly in tests/ | https://code.claude.com/docs/en/memory (Path-specific rules) |
| d3-mc-053 | allowed-tools only pre-approves tools; disallowed-tools denies calls while the skill is active | https://code.claude.com/docs/en/skills (frontmatter reference) |
| d2-mc-036 | enums guide tool inputs; strict tool use guarantees schema-valid inputs | https://platform.claude.com/docs/en/build-with-claude/structured-outputs |
| d3-mc-052 | hook types: command, HTTP, MCP tool, prompt and agent hooks; prompt hooks send a single-turn evaluation to a model | https://code.claude.com/docs/en/hooks |
| d2-mc-035 | the 2026-07-28 MCP specification is released and deprecates roots, sampling and logging (at least twelve months of support) | https://blog.modelcontextprotocol.io/posts/2026-07-28/ |
| d4-mc-036 | JSON outputs (output_config.format) make the response follow the schema; strict tool use validates tool inputs | https://platform.claude.com/docs/en/build-with-claude/structured-outputs |

### Retagging

The task tags of the 1.0.0 file used the author's own task numbering in domains 3 and 4, which did not match the guide. All task tags now follow the task statements of CCAR-F guide 1.2; question text, options and answers of these items are unchanged.

| Items | Old task | New task |
|---|---|---|
| d3-mc-007, 008, 009, 027, 028, 029 | 3.3 | 3.4 Plan mode vs direct execution |
| d3-mc-010, 011, 012, 030, 031, 032 | 3.4 | 3.1 (Claude Code hooks as enforced configuration) |
| d3-mc-019 | 3.2 | 3.1 |
| d3-mc-014, 017 | 3.5 | 3.6 |
| d3-mc-037, 038 | 3.6 | 3.6 (task name tag added) |
| d3-mc-013, 033 | 3.5 | 2.3, domain changed to Tool Design & MCP Integration |
| d3-mc-034, 035 | 3.5 | 1.3, domain changed to Agentic Architecture & Orchestration |
| d3-mc-015 | 3.5 | 5.4, domain changed to Context Management & Reliability |
| d3-mc-020 | 3.1 | 5.4, domain changed to Context Management & Reliability |
| d3-mc-018 | 3.1 | 1.7, domain changed to Agentic Architecture & Orchestration |
| d4-mc-004, 005, 006, 020, 021, 022 | 4.2 | 4.3 |
| d4-mc-007, 008, 009, 023, 024, 025 | 4.3 | 4.4 |
| d4-mc-010, 011, 012, 016, 026, 027, 028 | 4.4 | 4.5 |
| d4-mc-002, 003, 018 | 4.1 | 4.2 |
| d4-mc-015 | 4.5 | 4.2 |
| d4-mc-013, 014, 030, 031 | 4.5 | 4.1 |

Items moved to another domain keep their id, so the d<n> prefix of these ids no longer always matches the domain. The name tag next to each task tag was normalized for domains 3 and 4 (for example 'Plan Mode vs Direct Execution').
