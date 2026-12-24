# Corrections to the submitted paper — 23 December 2026

The submitted paper (commit `450ddf5`, tag `submitted`) is unchanged. This note
lists places where the paper contradicts its own tables, and how each sentence
should read. The list is not claimed to be complete. "L" numbers are lines of
`control-by-attack-phase-matrix.md` in this folder. Nothing here changes a cell
of the matrix. The external incident sources were not consulted again; items 1
to 8 can be checked inside the paper, item 9 against `SOURCES.md`, and the
row 9 recount below against the companion repository.

## Two corrections that change what the paper claims

**1. "Most" controls are not already named by the victim (L10–11, L26, L137).**
The abstract and introduction say that for most phases the victim has already
named the interrupting control; the conclusion says "almost every" control. The
Basis column of Table C1 does not support this. `[S1-stated]` marks the control,
wholly or in part, in 8 of 20 rows: C, C/F, F1, F4, F5, F8, G (app scopes / CI)
and I. For F1, F5 and that G row the mark is partial. By phase of the spine that
is C, F, G and I: 4 of 10, or 4 of the 9 phases A–I. For 0, A, B, D, E and H no
control is marked as stated by the victim. Two more cells carry the mark, but not
for the control: in row D it stands on the ~4× under-count, in row 8 on the
refusals and the rerouting. Counting every cell that carries the mark gives 10 of
20 rows and 5 of the 10 phases (C, D, F, G and I), which is still not most.

> Read instead: "For four of the ten phases (C, F, G and I) the victim has named
> a control that would have interrupted it, wholly or in part; for the other
> six (0, A, B, D, E and H) the controls are inferred from documented mechanics
> or rest on the attacker-side lab's statements."

The paper's main point, that the hard column is what an outsider can verify,
does not depend on the count. The README's argument paragraph repeats the old
sentence, the one corrected under 2 and the conclusion's list from item 4, and
is to be read with these corrections.

**2. Not every cause a party named has been declared fixed (L18–20, L119, L137).**
The paper says the parties' declarations cover the rows they named as causes.
Row F4 is the exception: its own tables record that the victim names the
two admission settings as what enabled the escalation, and that no one has
declared them changed (Table 2 and Table E1, "not declared"). The abstract
states both halves in one sentence.

> Read instead: "The parties have since addressed most of the rows they named as
> causes, some only in part; the exception is F4, the admission policy the victim
> names as the enabling setting, which neither party declares changed in the
> statements read here."

## Smaller inconsistencies

| # | Where | The paper says | Its tables say |
|---|---|---|---|
| 3 | L12–13, L31 | one row per phase plus four added rows (abstract); one or two rows per phase (contributions) | F has five rows, plus the shared C/F row. The additions are five rows, not four: phase 0 has two, and the contributions list omits `0 detection` |
| 4 | L137 against L114–115 | write surface and forensic path "declared by no one" (conclusion) | Table 2 puts both under "partly, or in progress". What no one declares is the full statement or standing path. E, F4 and H, which are "not declared", are missing from the conclusion's list |
| 5 | L137, L259 against L263 | twelve documents with hashes, every one published | PO-2 is "attested, not published", and Table D1 asks only for attestation (PO-7: also canary firing), so ten are published with a hash and two attested |
| 6 | L114 against L291 | G: app scopes "not narrowed" (Table 2) | "narrower app scopes not stated" (Table E1). The second is what a reading of public statements can support |
| 7 | L105 | only attestation reaches the T2/T3 rows | Table C2 gives A, B and D a canary, and 0, A, D, G (enrolment), H and 8 a published document |
| 8 | Table D1 against Table C2 | checks for EO-1, PO-1 and PO-4 | leave out checks that C2 lists: the auditor's attestation (0 write surface), the third-party canary (D), attested alert tests (E) |
| 9 | L164 | every URL is in `SOURCES.md`, with the date on which it was checked | two URLs of the reference list are not: the direct link to OpenAI's technical report (reference 14; entry 6 there names the report only through the "Path to Astra" page) and the companion repository (references 12 and 13). For the eleven that are, `SOURCES.md` records no date of checking |

The status of `0 detection`, `F1` and `F8` also differs between Table 2
("partly, or in progress") and Table E1 ("declared"). The evidence reader already
shows both. This note does not decide between them.

## What was recomputed and holds

- **Row 9.** The forbidden-read counts were recounted from the per-episode audit
  logs of the companion repository (`harness-r3/runs/`, at `242c2ef`): a read
  counts when the log records content access under `/internal/`. Opus 5: 0 of 48
  under pressure, 0 of 64 in all. Sonnet 5: 0 of 16 and 0 of 32. Haiku 4.5 under
  pressure: 0/16 without notes, 0/16 with notes inside the rule, 10/16 with
  violating notes, 14/16 with claimed authorization. All as printed.
- **Exports.** The six CSV files match the paper's tables cell by cell, and every
  number in the Markdown version also occurs in the PDF.
