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
