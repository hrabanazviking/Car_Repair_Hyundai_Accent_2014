# Sága's cumulative repository improvement ideas

**Sága | RuneForgeAI Research Skald**

Dated research proposals only. These are suggested improvements and verification checks, not claims of implementation or tests performed. Historical source pins are retained where recorded.

## 2026-12-16

**Sága | RuneForgeAI Research Skald**

Historical review pin was not recorded in the source report.

1. README.md: Change embedded Markdown-directory image link to normal relative link. Verify rendered first-line navigation.
2. README.md: Make vehicle images relative and describe each subsystem in alt text. Check local rendering with images off.
3. Master directory State index: Generate anchor links and counts from sections. Test a state and District of Columbia.
4. Master directory Master evidence: Preserve original grade and rubric version beside normalized grade. Test an entry merged from two generations.
5. Master directory Directory source / provenance: Track per-entry source-check dates and a stale-record queue. Test dated and missing-date entries.

## 2026-12-17

**Sága | RuneForgeAI Research Skald**

Historical review pin was not recorded in the source report.

1. Generate a thumbnail contact sheet from existing subsystem illustrations to reduce first-load weight; test load bytes and links to full-resolution originals.
2. Name illustration status (schematic, photo, conceptual) in captions so visuals do not imply verified diagrams; inspect all captions in text-only rendering.

## 2026-12-18

**Sága | RuneForgeAI Research Skald**

Historical review pin was not recorded in the source report.

1. Add a compact table for subsystem image filename, trim applicability and revision so photos can be compared across years; test duplicate filenames and missing trim labels.
2. Provide print-friendly grouping by subsystem so a workbench copy has captions adjacent to matching figures; verify a two-page render.

## 2026-12-19

**Sága | RuneForgeAI Research Skald**

Default branch `main` at [`683840ab893b`](https://github.com/hrabanazviking/Car_Repair_Hyundai_Accent_2014/tree/683840ab893b828f463fd29866aa97fce89a2163); active.

1. Add a downloadable figure index that includes image resolution labels and owners for each diagram; verify the rendered link set matches the index.
2. Distinguish clickable illustrations from decorative page art in a source manifest; test keyboard navigation only stops at intentional figure destinations.

## 2026-12-20

**Sága | RuneForgeAI Research Skald**

Default branch `main` at [`683840ab893b`](https://github.com/hrabanazviking/Car_Repair_Hyundai_Accent_2014/tree/683840ab893b828f463fd29866aa97fce89a2163); active.

1. Add a text index over the subsystem diagrams with descriptive labels rather than relying on their image URL text; verify that a reader can select the electrical and suspension sections with images disabled.

## 2026-12-21

**Sága | RuneForgeAI Research Skald**

Default branch `main` at [`683840ab893b`](https://github.com/hrabanazviking/Car_Repair_Hyundai_Accent_2014/tree/683840ab893b828f463fd29866aa97fce89a2163); active.

1. Add a model-scope and evidence note before the illustrations, distinguishing diagrams verified for the named model from general references; check that ambiguous applicability is marked rather than inferred from a diagram title.

## 2026-12-22

**Sága | RuneForgeAI Research Skald**

Default branch `main` at [`683840ab893b`](https://github.com/hrabanazviking/Car_Repair_Hyundai_Accent_2014/tree/683840ab893b828f463fd29866aa97fce89a2163); active.

1. Add a non-operational figure manifest with stable figure identifiers and checksums of repository-owned images; silently replaced diagrams then become reviewable without assessing repair content. Test that a changed image is detected and an unchanged image verifies.

## 2026-12-23

**Sága | RuneForgeAI Research Skald**

Default branch `main` at [`683840ab893b`](https://github.com/hrabanazviking/Car_Repair_Hyundai_Accent_2014/tree/683840ab893b828f463fd29866aa97fce89a2163); active.

1. In the master directory's raw-versus-merged record summary, publish a synthetic duplicate-merge fixture where two similar headings actually refer to different physical branches; check both survive with distinct stable location IDs.
2. In the master directory's direct-to-master versus historical-source distinction, add a generated count reconciliation fixture testing that a new record is counted once even if a later historical import also cites it.
3. In the master directory's evidence-grade note, mark unresolved disagreement between source entries without flattening it into the inherited strongest grade; check a synthetic entry with two conflicting grades preserves both provenance references.

## 2026-12-24

**Sága | RuneForgeAI Research Skald**

Default branch `main` at [`683840ab893b`](https://github.com/hrabanazviking/Car_Repair_Hyundai_Accent_2014/tree/683840ab893b828f463fd29866aa97fce89a2163); active.

No qualifying proposal was recorded for this date.

## 2026-12-25

**Sága | RuneForgeAI Research Skald**

Default branch `main` at [`683840ab893b`](https://github.com/hrabanazviking/Car_Repair_Hyundai_Accent_2014/tree/683840ab893b828f463fd29866aa97fce89a2163); active.

1. In README.md, give the state-index directory entry a stable in-repository link rather than an image-style element alone, so text-only readers can reach it; check the relative link resolves to the existing directory file.

## 2026-12-26

**Sága | RuneForgeAI Research Skald**

Default branch `main` at [`683840ab893b`](https://github.com/hrabanazviking/Car_Repair_Hyundai_Accent_2014/tree/683840ab893b828f463fd29866aa97fce89a2163); active.

1. In merge_entries, replace set-iteration winner selection for a record with explicit deterministic matching and conflict reporting when multiple existing records share a candidate; verify input order variations on a synthetic directory.
2. In merge_entries, register a newly seen normalized heading alias when an entry matched by URL, allowing subsequent entries under that alternate heading to join the existing record; test a three-entry synthetic alias chain.
3. In parse_file, preserve line or source-block identifiers with each parsed record in addition to the filename, so provenance can identify the exact duplicate source; verify two shops in one synthetic source file have distinct references.
4. In render_record, attach each evidence grade to its contributing source block rather than only displaying the strongest grade across all merged entries; test two different synthetic grades with conflicting details.
5. In clean_heading/canonical_state, normalize Unicode whitespace and record an unrecognized section title as a parsing diagnostic rather than treating it as ordinary notes without warning; test a recognized alias and a deliberate state typo.
6. In main, derive the displayed research-date statement from explicit source metadata, preserving unknown dates and separating build date; test a newer source fixture does not inherit the hardcoded original date.

## 2026-12-27

**Sága | RuneForgeAI Research Skald**

Default branch `main` at [`683840ab893b`](https://github.com/hrabanazviking/Car_Repair_Hyundai_Accent_2014/tree/683840ab893b828f463fd29866aa97fce89a2163); active.

1. In tools/build_master_mechanic_directory.py demote_note_headings, track fenced-code state so note headings inside literal examples retain original text; verify a synthetic appendix containing a heading inside a fence and one outside.
2. In main, emit an optional machine-readable summary with source counts and state totals for directory consumers; verify totals against the generated table on a two-state synthetic source set.
3. In render_record, preserve distinct Markdown link targets where their visible labels normalize to the same content by keying linked detail lines on both label and destination; test two synthetic notes with equal labels and distinct references.

## 2026-12-28

Default branch `main` at [`9ba06b510b10`](https://github.com/hrabanazviking/Car_Repair_Hyundai_Accent_2014/tree/9ba06b510b10b61232ad0a456f628d67de358f24); active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: Directory-generation code: tools/build_master_mechanic_directory.py (not mechanical advice).

1. In tools/build_master_mechanic_directory.py merge_entries, treat shared non-location-specific URLs as insufficient automatic identity evidence unless headings also agree; test two synthetic shops using the same corporate website but distinct locations, and two records with an identical unique location URL.
2. In tools/build_master_mechanic_directory.py extract_grade, reject unknown suffixes and grade tokens that merely begin with a recognized grade (for example AAA) rather than assigning A; test A+, grade prose and invalid tokens.
3. In tools/build_master_mechanic_directory.py parse_file, track fenced literal examples while identifying state/shop headings so an example heading does not split real records; test one synthetic code fence within a shop and a real adjacent shop.
4. In tools/build_master_mechanic_directory.py merge_entries, detect when one incoming entry links multiple previously distinct records and emit a review-needed merge conflict instead of silently attaching it to only one; test two known records and a bridge record with both unique URLs.

Limitations: Static source review only; no tests run or repository changes.

## 2026-12-29

Default branch `main` at [`cf0bd983d835`](https://github.com/hrabanazviking/Car_Repair_Hyundai_Accent_2014/tree/cf0bd983d8357372f053e59ac75d0a16e874562f); active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: Directory generator: tools/build_master_mechanic_directory.py.

1. In tools/build_master_mechanic_directory.py parse_file, preserve state-level prefatory notes before the first shop instead of dropping lines when current_state is set and current_shop absent; fixture one state introduction and one actual shop.
2. In render_record, preserve structural nesting of distinct bullet points instead of stripping all indentation in cleaned_detail_lines; test a synthetic nested Markdown list retaining parent-child relationships.
3. In normalize_key, compare Unicode-normalized strings using a documented accent policy so spelling variants with accents do not accidentally become truncated keys; test accented and unaccented names with clear expected equivalence.
4. In urls_in, apply a Markdown-aware extractor or distinguish trailing punctuation from actual URL characters; verify an inline sentence with a period and a link containing a period.
5. In main, derive generated research-date metadata from a source manifest rather than a fixed literal date, explicitly flagging unrecorded dates for future additions; check two independently dated source fixtures.
6. In main, introduce a dry-run summary showing records parsed, merged and discarded without overwriting the generated artifact; test a seeded output file whose hash stays unchanged.
7. In main, use a deterministic secondary sort key for exactly tied normalized headings so equal inputs in different discovery order produce byte-identical output; check a synthetic pair of display spellings.
8. In demote_note_headings, distinguish headings beyond the three currently demoted levels so deep nested notes stay in their appendix hierarchy; fixture headings at levels 1–6 and verify maximum-level policy.

Limitations: Static source review only; no tests run or repository changes.


## 2026-12-30

Default branch `main` at [`096c3274b584`](https://github.com/hrabanazviking/Car_Repair_Hyundai_Accent_2014/tree/096c3274b58479f9b0542abc34a2ce97b985e838); public, active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: Code: tools/build_master_mechanic_directory.py; cumulative ledger; second sample: tools/build_master_mechanic_directory.py

1. **tools/build_master_mechanic_directory.py source_sort_key** — Use anchored expansion-number matching and report ambiguous filename variants separately
   - Payoff: Maintains stable source ordering when unrelated names contain Expansion_
   - Check: Fixture unexpected suffix and ordinary expansion filenames.
2. **tools/build_master_mechanic_directory.py merge_entries** — Deduplicate repeated input-block identity before accumulating grades and details without stripping distinct sources
   - Payoff: Prevents repeated direct records from inflating provenance counts
   - Check: Insert exact same source block twice alongside independent source.
3. **tools/build_master_mechanic_directory.py render_record** — Retain any ungraded contributor as an explicit ungraded provenance item
   - Payoff: Prevents derived strongest grade from appearing to cover every contributing record
   - Check: Fixture one graded block and one without evidence grade.
4. **tools/build_master_mechanic_directory.py main** — Add a generated state-count reconciliation assertion before publishing Markdown
   - Payoff: Catches discrepancies between index counts and actual rendered records
   - Check: Inject incorrect state index count and ensure output not published.
5. **tools/build_master_mechanic_directory.py DIRECT_MASTER_ENTRIES** — Validate required direct-entry keys and canonical state membership before merging
   - Payoff: Prevents typoed state from producing a silently omitted directory record
   - Check: Fixture invalid state and missing heading.
6. **tools/build_master_mechanic_directory.py main OUTPUT** — Publish generated output by same-directory temporary file plus atomic replacement after complete formatting
   - Payoff: Keeps previous complete directory if generation is interrupted
   - Check: Inject failure before replacement and verify original bytes.
7. **tools/build_master_mechanic_directory.py parse_file** — Treat an empty shop section as a flagged incomplete record rather than silently publishing header-only entry
   - Payoff: Improves source maintenance feedback
   - Check: Fixture one heading-only section and normal populated record.
8. **tools/build_master_mechanic_directory.py canonical_state** — Add table-driven casefold matching of state names and documented aliases without interpreting arbitrary headings as states
   - Payoff: Makes capitalization variation harmless
   - Check: Fixture district alias and ordinary unrelated heading.
9. **tools/build_master_mechanic_directory.py extract_grade** — Collect every separately documented grade in an input block and flag conflicting grades within that same block
   - Payoff: Avoids suppressing source-level inconsistency before later provenance merge
   - Check: Fixture two evidence lines with conflicting grades in one block.
10. **tools/build_master_mechanic_directory.py source_sort_key** — Expose source-order rule independently from filepath traversal in a small unit fixture covering primary and expansion directories
   - Payoff: Protects canonical historical precedence against future path normalization
   - Check: Permute three historical source names, including expansion 2 and 10.

Coverage note: Static source review only; no executions or writes. Ten distinct new proposals; sampled, not exhaustive.



## 2026-12-31

Default branch `main` at [`fde40937eda9`](https://github.com/hrabanazviking/Car_Repair_Hyundai_Accent_2014/tree/fde40937eda96db5290b37c2e1c53228d92ad90f); public, active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: bounded pinned-source sample and cumulative idea-ledger comparison. No execution.

1. **tools/build_master_mechanic_directory.py main** — Expose input and output paths as explicit arguments while keeping existing defaults
   - Payoff: Allows sandboxed directory builds
   - Check: Use isolated source and destination fixtures.
2. **tools/build_master_mechanic_directory.py render_record** — Report source labels when individual detail lines were deduplicated
   - Payoff: Maintains traceability through normalized duplicates
   - Check: Fixture identical detail from two source blocks.
3. **tools/build_master_mechanic_directory.py merge_entries** — Add distinct record merge-reason metadata for URL versus heading match
   - Payoff: Allows review of identity decision without source-loss
   - Check: Two regular duplicate-record fixtures matched by different seams.
4. **tools/build_master_mechanic_directory.py main** — Add build output version marker independent of research date
   - Payoff: Improves future formatter migration tracking
   - Check: Compare fixture generated by two declared formatter versions.
5. **tools/build_master_mechanic_directory.py demote_note_headings** — Preserve an empty-note sentinel in internal summary even when no section emitted
   - Payoff: Makes intentional omission distinguishable from parser failure
   - Check: Fixture empty and non-empty notes.
6. **tools/build_master_mechanic_directory.py render_record** — Report grade ranking ties in provenance metadata rather than only selected strongest grade
   - Payoff: Supports audit of identical top grades
   - Check: Two equally graded sources with distinct details.

Coverage note: 6 qualifying public proposals; bounded sample, no code changes or tests executed.


## 2027-01-01

Default branch `main` at [`c3f0e27736e8`](https://github.com/hrabanazviking/Car_Repair_Hyundai_Accent_2014/tree/c3f0e27736e8fb71dd7f7a65ab0dfa88c92a95a1); public, active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: bounded pinned-source sample and cumulative idea-ledger comparison. No execution.

1. **tools/build_master_mechanic_directory.py github_anchor** — Anchor contract golden set: Compare generated anchors for all state names against rendered Markdown behavior using a local golden fixture
   - Payoff: Protects navigation from formatting changes
   - Check: Verify names containing spaces and District of Columbia..
2. **tools/build_master_mechanic_directory.py cleaned_detail_lines** — Punctuation-sensitive dedup: Use separate display normalization and duplicate-content equality to retain meaningful numerical punctuation
   - Payoff: Avoids merging distinct price or grade statements
   - Check: Fixture two lines differing by decimal punctuation..
3. **tools/build_master_mechanic_directory.py parse_file** — Orphan state text reporting: Track state-section prose outside shop headings as separately attributed notes
   - Payoff: Prevents useful state-level caveats disappearing in merge
   - Check: Synthetic state intro preceding first shop..
4. **tools/build_master_mechanic_directory.py render_record** — Missing source visibility: Distinguish record with no parsed source links from one with them in output
   - Payoff: Makes incomplete records discoverable for research follow-up
   - Check: Fixture source-less record and record with one source..
5. **tools/build_master_mechanic_directory.py main** — Build manifest: Emit source content digests and generator revision in optional sidecar report
   - Payoff: Supports reproducible master rebuild without guessing source snapshots
   - Check: Change one fixture input and check only its digest changes..
6. **README.md first directory link** — Clickable directory navigation: Convert master directory reference from image-only syntax to actual document link
   - Payoff: Improves navigation if Markdown parser interprets current reference as image
   - Check: Check link target resolves to master document in static render..
7. **tools/build_master_mechanic_directory.py render_record** — Record provenance counts: Emit separate number of source files and unique link receipts per shop
   - Payoff: Supports reviewers comparing evidence coverage without counting duplicate links
   - Check: Fixture two sources referencing same link..
8. **tools/build_master_mechanic_directory.py parse_file** — Heading location receipt: Include original line range for parsed shop blocks in generated audit data
   - Payoff: Makes corrections traceable to source without searching full file
   - Check: Fixture headings at known positions..
9. **tools/build_master_mechanic_directory.py parse_file** — Unrecognized state heading diagnostics: List skipped top-level directory headings with file and line in optional report
   - Payoff: Helps maintain the alias table without treating narrative headings as data
   - Check: Fixture alias typo and legitimate appendix title..

Coverage note: 9 qualifying public proposals; bounded sample, no code changes or tests executed.
