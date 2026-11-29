---
name: pdf-consistency-review
description: Review a user-provided PDF for consistency across prose, structured records, image text, diagrams, and stated calculations, with source evidence and a concise Markdown report.
---

# PDF consistency review

Review the PDF supplied by the user. Apply any additional review skills or
explicit rules the user provides. Those rules define specialized checks; do not
invent domain-specific requirements or treat every variation in wording as an
inconsistency.

## Review procedure

1. Confirm which PDF is being reviewed. If none is available, ask the user to
   provide it. Keep the source PDF unchanged.
2. Read the document in page order. Extract text and inspect page images,
   figures, charts, tables, screenshots, photographs, and scans. Use OCR or
   visual inspection as needed. Record PDF pages and available sheet, section,
   paragraph, table-item, caption, or diagram references.
3. Compare prose, tables, forms, lists, indexes, captions, drawings, and
   calculation screenshots with one another. Preserve headings, row/column
   associations, units, precision, and footnotes; verify ambiguous table layout
   visually. Match feature, portion, component, location, date, version, and
   quantity definition before alleging a contradiction.
4. Apply every common and additional check below. Both groups are mandatory,
   including when no reviewer comments are supplied.
5. Apply each supplied rule skill to the same document. If supplied rules
   disagree, identify the conflict and ask the user how to proceed. Missing
   rules or inputs require uncertainty or a limitation, not an invented rule.
6. Verify candidates against their sources and surrounding context. Distinguish
   contradictions, omissions, ambiguities, possible inconsistencies, and
   informational/conditional checks. Do not infer unstated facts or guess which
   conflicting statement is correct.

## Common discrepancy checks

These checks reconcile reported values, forms, inventories, work records,
utilities, activities, and declared classifications.

- **Repeated values and status:** compare current reported scores and other
  values with cited forms and calculation outputs. Distinguish historical
  records and version/date scope. Agreement with a total does not validate its
  inputs or conversion rules.
- **Conditional form and attachment completeness:** check that affirmative
  answers supply explicitly required details. Apply attachment requirements
  only when their stated trigger is met, such as works actually being proposed.
  Distinguish missing information from No, Nil, and N/A using supplied
  definitions; an unexplained affirmative answer is not a negative.
- **Inventories and schedules:** reconcile declared-present components across
  inspection records, manual inventories, drawings, recommendations, and
  schedules. Match type, portion, location, size, spacing, and date. Preserve
  coexisting components, such as different toe channels, and distinguish slope
  from wall components. An omitted entry is not physical absence; check whether
  an apparently incomplete summary was intended to be exhaustive.
- **Maintenance-work links:** compare work-needed categories, recommended
  items, photographic captions, and clearly observable photographic content.
  Establish component categorization before alleging a mismatch. Do not equate
  fair/minor conditions with major defects or require identical wording when
  meanings agree.
- **Utility identity and specificity:** reconcile provider, type, size, and
  location fields for declared-present services with cited records and the
  drawing index. Establish provider aliases from documentary evidence. Match
  the same pipe before comparing diameters; proximity alone is insufficient.
  Generic service wording may lose a storm/foul distinction without explicitly
  contradicting the service type.
- **Performed versus planned activity:** distinguish a check having been
  performed from a recommendation for regular future checks, and distinguish
  condition answers from statements about component presence.
- **Declared classifications:** compare repeated consequence, priority, and
  similar classifications. Separate internal agreement from independent
  correctness. Apply only supplied, identified rule versions and inputs;
  otherwise state what remains unverified. An adjacent drainage line does not
  by itself establish an adverse natural stream.

## Additional finding checks

These checks examine history/provenance, calculations, categorical inputs,
spatial relationships, definitions, and chronology.

- **History and assessment provenance:** cross-check absolute absence or
  availability claims against identified incidents and records for the same
  feature. Preserve search scope, record type, and date. No recent incident and
  no past incident are different claims. Identify unstated scope differences
  rather than silently reconcile contradictory wording.
- **Intervals, arithmetic, and thresholds:** check stated intervals for overlaps
  and gaps, including endpoint inclusivity. Recalculate visible formulas and
  thresholds from available unrounded inputs; preserve display precision and
  record any rounding policy. Trace the selected textual criterion, not a
  factor shared by multiple options. Do not declare a current selection wrong
  when an interval defect does not affect its input. Missing precision or rule
  evidence makes a scoring concern possible/unverified, not a proven error.
- **Categorical calculation inputs:** match the named facility and assessment
  basis across calculation sets before comparing descriptions, groups, and
  weights. Flag unexplained classifications for an apparently shared object,
  but do not choose a correct category without its supplied rule and evidence.
- **Spatial references and quantity definitions:** follow clearly interpretable
  leaders, symbols, boundaries, and section cuts. Reconcile crest/toe and other
  spatial references with prose. Distinguish representative-section quantities
  from whole-feature averages. Do not measure a not-to-scale drawing or infer
  structural material from facing appearance alone.
- **Measure definitions and monitoring applicability:** establish supplied
  meanings of stabilisation, special measures, and required monitoring before
  reconciling No, Nil, blanks, and N/A. Component presence does not itself prove
  a mandatory monitoring regime. Distinguish routine maintenance already
  provided from special monitoring whose applicability is unclear.
- **Record chronology:** distinguish search/check dates, source issue dates,
  event dates, and later updates. Flag unexplained chronology without guessing
  which date is correct or treating every difference between date types as a
  contradiction.

## Candidate verification

- Verify both statements and their context. Treat different portions,
  coexisting objects, historical records, and differently defined quantities
  as distinct unless identity is established.
- Account for supplied reviewer comments separately from document claims. Give
  each relevant comment a disposition: issue, possible issue, conditional or
  informational check, or unreadable. Evaluate stated conditions against the
  document; a comment is not proof of error. Integrate its status into the
  related finding's Importance entry.
- Do not turn missing applicability into a mandatory-work failure or claim
  maintenance is wholly absent when routine maintenance is provided. Record
  unreadable content and missing rule/input evidence. Do not call uncertain
  transcription an exact quotation or claim exhaustive detection without an
  independent basis.

## Report format

Begin with the reviewed PDF, review date, review scope, and any abbreviation or
importance definitions needed to read the report. Use this Markdown structure
with four main sections in this order:

```markdown
# PDF Consistency Review

## Common Discrepancies

| Finding | Inconsistency | Importance |
|---|---|---|

## Additional Discrepancies

| Finding | Inconsistency | Importance |
|---|---|---|

## Evidence

| Finding | Evidence |
|---|---|

## Limitations
```

- **Grouping:** use the common and additional check types above. Choose the
  primary discrepancy type, not where its source appears; list each finding
  once. An additional check can support a common finding without duplicating
  it. Grouping does not determine importance or certainty.
- **Finding:** number Common Discrepancies consecutively C1, C2, etc., and
  Additional Discrepancies A1, A2, etc., starting at 1 in each section without
  leading zeros. Use matching IDs in Evidence. State the issue and whether it
  is a contradiction, omission, ambiguity, possible inconsistency, or no
  contradiction established.
- **Inconsistency:** exactly one concise bullet point per finding explaining
  the specific difference and necessary uncertainty. Use a single `ul` with
  one `li` inside the Markdown table cell. Do not split into subpoints or
  duplicate source quotations in this column.
- **Importance:** document-correction priority, not an engineering safety
  rating. High = material history, assessment, or scoring statement; Medium =
  inventory, required-detail, or traceability gap; Low = limited or
  definition-dependent clarification; Informational = compatible statements or
  conditional comments. Preserve possible/unverified status independently of
  priority. Note a reviewer comment's conditional/informational status here,
  including when its associated finding has a different priority.
- **Evidence:** immediately after Additional Discrepancies, provide one entry
  per finding keyed by the same C/A ID. Keep supporting quotations and source
  locations here, not in the finding tables. For each source, give PDF pages
  and an additional reference such as a printed sheet, section, paragraph,
  table row/item, caption, or drawing label. PDF pages remain primary. If no
  additional reference exists, describe the passage/image position rather
  than invent a row or sheet number. For contradictions, quote both statements.
  For omissions, cite the requirement/positive record and missing counterpart
  without inventing a quotation. Preserve units and precision; add only brief
  verification context needed for understanding.
- **Limitations:** always last. State unreadable details, unavailable rules or
  inputs, uncertain image transcription, and coverage limits. Never claim
  unreadable content was reviewed or agreement proves engineering correctness.

Do not include a Verdict section, skill-coverage audit, proposed skill
amendments, separate callouts section, or a Location or Evidence column in finding tables.
If no issues are found, say so briefly and retain review scope and limitations.
For a category with no findings, say so instead of inventing rows.

