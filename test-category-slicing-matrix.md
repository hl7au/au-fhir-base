# Observation.category slicing — test matrix

Test-only scaffolding for FHIR-58193. **Not for publication.** Everything here is confined
to this branch (`test-obs-category-slicing-2`).

## The two designs being compared

| | discrimination mechanism |
|---|---|
| **original** (as published to 6.0.0) | two `value` discriminators on `coding.system` and `coding.code`; `fixedUri`/`fixedCode` on the child elements of the fixed slice; fixed `coding.system` plus an **extensible** binding on the variable slice |
| **replacement** (FHIR-58193) | one `value` discriminator on `$this`; `patternCodeableConcept` on the fixed slice; a **required** binding to an extensional NCTS value set, and no pattern, on the variable slice |

The replacement's variable slice relies on R4 profiling §5.1.0.11, which permits a required
binding to an extensional value set as a discrimination mechanism. The publisher renders it
as a `$this memberOf '<value set>'` discriminator. Both bound value sets are extensional and
small (18 and 13 concepts) and resolve on `tx.hl7.org.au` and `tx.ontoserver.csiro.au`, but
**not** on `tx.fhir.org/r4`.

## Four arms

The variable slice is `0..*` in both published designs, so a category that matches no slice is
silently tolerated under open slicing and the binding is never reached. Each design therefore
also gets a derived profile raising that slice to `1..1`, which forces the discrimination
mechanism to engage. Divergence within a column isolates cardinality; divergence across
columns isolates the design.

| arm | profile | instance suffix |
|---|---|---|
| replacement, as published | `au-pathologyresult` / `au-imagingresult` | *(none)* |
| replacement, slice mandatory | `…-test-mandatory` | `-mand` |
| original, as published | `…-test-original` | `-orig` |
| original, slice mandatory | `…-test-original-mandatory` | `-orig-mand` |

The two `-test-original` profiles are verbatim copies of the pre-FHIR-58193 definitions taken
from `86a2f16f`, with only `id`/`url`/`name`/`title`/`status`/`description` changed. They derive
directly from `Observation`, **not** from the published profiles, so they cannot inherit the
replacement slicing.

Every one of the 20 category shapes exists in all four arms with byte-identical category
content: 80 instances.

## Cases — pathology

`observation-catslice-path-NN-*.xml` (× 4 arms)

| # | category content | probes |
|---|---|---|
| 01 | lab | variable slice absent |
| 02 | lab ; CH | the intended two-CodeableConcept shape |
| 03 | lab + CH in one CC | can one CodeableConcept satisfy two slices? |
| 04 | lab + exam ; CH | additional code from the same code system |
| 05 | exam + lab ; CH | as 04, fixed code second — position independence |
| 06 | lab + SCT translation ; CH | translation alongside the fixed coding |
| 07 | lab ; RAD | real `v2-0074` code outside the bound value set |
| 08 | CH | mandatory fixed category absent |
| 09 | text only | no coding to discriminate on |
| 10 | code, no system ; CH | does the mechanism need both? |
| 11 | system, no code ; CH | does the mechanism need both? |

## Cases — imaging

`observation-catslice-img-NN-*.xml` (× 4 arms)

| # | category content | probes |
|---|---|---|
| 01 | imaging | variable slice absent |
| 02 | imaging ; 51185008 | the intended two-CodeableConcept shape |
| 03 | imaging + 51185008 in one CC | can one CodeableConcept satisfy two slices? |
| 04 | imaging + exam ; 51185008 | additional code from the same code system |
| 05 | exam + imaging ; 51185008 | as 04, fixed code second — position independence |
| 06 | imaging ; 39607008 | real SNOMED body structure outside the bound value set |
| 07 | 51185008 | mandatory fixed category absent |
| 08 | text only | no coding to discriminate on |
| 09 | system, no code ; 51185008 | does the mechanism need both? |

Codes: `exam` = `observation-category#exam`; `CH`/`RAD` = `v2-0074`; numerics are SNOMED CT.
`CH`, `SR` and `51185008` are value set members; `RAD` and `39607008` are real codes that are
**not** members. `display` is omitted throughout so a wrong-display error cannot be mistaken
for a slicing failure.

## Results

Build of 30 Nov 2026 01:14 UTC, commit `74ad5bda`, publisher **v3.0.8**. (First read on the
27 Nov v3.0.7 build of the same commit; every verdict below is identical on both, so the
publisher bump changed nothing.)

Preconditions verified before reading any case: `qa-txservers.html` lists `tx.hl7.org.au`
and resolves both `pathology-diagnostic-service-category-1` and
`imaging-anatomic-region-of-interest-1`; all 80 instances present; all six test profiles
generated snapshots without error. The errors not attributable to the test instances are all
pre-existing repository issues (duplicate resource titles, unresolvable `downloads.html`
links, `menu.xml href='#'`, SNOMED medication examples, a wrong LOINC display) — none involve
the test profiles.

### Verdict per case — pathology

| # | original | original + mandatory | replacement | replacement + mandatory |
|---|---|---|---|---|
| 01 | pass | min unmet 1/2; slice MISSING | pass | min unmet 1/2; slice MISSING |
| 02 | pass | pass | pass | pass |
| 03 | matches >1 slice; fixed value wrong ×2 | matches >1 slice; fixed value wrong ×2; min unmet 1/2; slice MISSING | matches >1 slice | matches >1 slice; min unmet 1/2; slice MISSING |
| 04 | fixed value wrong | fixed value wrong | pass | pass |
| 05 | fixed value wrong | fixed value wrong | pass | pass |
| 06 | fixed value wrong ×2 | fixed value wrong ×2 | pass | pass |
| 07 | pass | pass | pass | slice MISSING |
| 08 | slice MISSING | min unmet 1/2; slice MISSING | slice MISSING | min unmet 1/2; slice MISSING |
| 09 | slice MISSING | min unmet 1/2; slice MISSING | slice MISSING | min unmet 1/2; both slices MISSING |
| 10 | slice MISSING | slice MISSING | slice MISSING | slice MISSING |
| 11 | slice MISSING | slice MISSING | slice MISSING | slice MISSING |

Cases where the two designs diverge: **04, 05, 06** (and 03 partly — see findings).

### Verdict per case — imaging

| # | original | original + mandatory | replacement | replacement + mandatory |
|---|---|---|---|---|
| 01 | pass | min unmet 1/2; slice MISSING | pass | min unmet 1/2; slice MISSING |
| 02 | pass | pass | pass | pass |
| 03 | matches >1 slice; fixed value wrong ×2 | matches >1 slice; fixed value wrong ×2; min unmet 1/2; slice MISSING | matches >1 slice | matches >1 slice; min unmet 1/2; slice MISSING |
| 04 | fixed value wrong | fixed value wrong | pass | pass |
| 05 | fixed value wrong | fixed value wrong | pass | pass |
| 06 | pass | pass | pass | slice MISSING |
| 07 | slice MISSING | min unmet 1/2; slice MISSING | slice MISSING | min unmet 1/2; slice MISSING |
| 08 | slice MISSING | min unmet 1/2; slice MISSING | slice MISSING | min unmet 1/2; both slices MISSING |
| 09 | slice MISSING | slice MISSING | slice MISSING | slice MISSING |

Cases where the two designs diverge: **04, 05** (and 03 partly).

"pass" means no diagnostic above `information` on `Observation.category`; it is not silence —
see the severity tables. Totals on that definition: original **6/20**,
original+mandatory **4/20**, replacement **11/20**, replacement+mandatory **7/20**.

### Errors and warnings per case, as the validator reported them

Diagnostics anchored on `Observation.category`, plus the profile-level `Minimum` and
`Minimum_SLICE` errors which the validator anchors on `Observation`. Every entry is prefixed
with the severity the validator gave it, `err:` or `warn:`. A blank cell means no error or
warning at all. `information`-level diagnostics are omitted — three fire on category paths in
nearly every arm and none of them indicates a profile binding was checked; see finding 4.

Not counted: the two ambient warnings every instance carries regardless of arm
(`All_observations_should_have_a_performer` ×80, `OBSERVATION_LOINC_UNITS_REQUIRED` ×44) and
the `Observation.code` diagnostics on the imaging instances.

#### Pathology

| # | instance carries | original | orig + mand | replacement | repl + mand |
|---|---|---|---|---|---|
| 01 | lab only — no discipline |  | err:minUnmet, err:sliceMissing |  | err:minUnmet, err:sliceMissing |
| 02 | lab ; CH — the intended shape |  |  |  |  |
| 03 | lab + CH in one CC | err:match>1, err:fixedWrong×2 | err:match>1, err:minUnmet, err:sliceMissing, err:fixedWrong×2 | err:match>1 | err:match>1, err:minUnmet, err:sliceMissing |
| 04 | lab + exam ; CH — extra code, same CS | err:fixedWrong | err:fixedWrong |  |  |
| 05 | exam + lab ; CH — fixed code second | err:fixedWrong | err:fixedWrong |  |  |
| 06 | lab + SNOMED ; CH — translation | err:fixedWrong×2 | err:fixedWrong×2 |  |  |
| 07 | lab ; RAD — discipline not in bound VS |  |  |  | err:sliceMissing |
| 08 | CH only — fixed category absent | err:sliceMissing | err:minUnmet, err:sliceMissing | err:sliceMissing | err:minUnmet, err:sliceMissing |
| 09 | text only — nothing to discriminate on | err:sliceMissing | err:minUnmet, err:sliceMissing×2 | err:sliceMissing | err:minUnmet, err:sliceMissing×2 |
| 10 | code, no system | err:sliceMissing, warn:noSystem | err:sliceMissing, warn:noSystem | err:sliceMissing, warn:noSystem | err:sliceMissing, warn:noSystem |
| 11 | system, no code | err:sliceMissing, warn:noCode | err:sliceMissing, warn:noCode | err:sliceMissing, warn:noCode | err:sliceMissing, warn:noCode |

#### Imaging

| # | instance carries | original | orig + mand | replacement | repl + mand |
|---|---|---|---|---|---|
| 01 | imaging only — no region |  | err:minUnmet, err:sliceMissing |  | err:minUnmet, err:sliceMissing |
| 02 | imaging ; region — the intended shape |  |  |  |  |
| 03 | both in one CC | err:match>1, err:fixedWrong×2 | err:match>1, err:minUnmet, err:sliceMissing, err:fixedWrong×2 | err:match>1 | err:match>1, err:minUnmet, err:sliceMissing |
| 04 | imaging + exam ; region — extra code, same CS | err:fixedWrong | err:fixedWrong |  |  |
| 05 | exam + imaging ; region — fixed code second | err:fixedWrong | err:fixedWrong |  |  |
| 06 | imaging ; 39607008 — region not in bound VS |  |  |  | err:sliceMissing |
| 07 | region only — fixed category absent | err:sliceMissing | err:minUnmet, err:sliceMissing | err:sliceMissing | err:minUnmet, err:sliceMissing |
| 08 | text only — nothing to discriminate on | err:sliceMissing | err:minUnmet, err:sliceMissing×2 | err:sliceMissing | err:minUnmet, err:sliceMissing×2 |
| 09 | system, no code | err:sliceMissing, warn:noCode | err:sliceMissing, warn:noCode | err:sliceMissing, warn:noCode | err:sliceMissing, warn:noCode |

#### Labels

| label | severity | validator message id | means | n |
|---|---|---|---|---|
| `err:fixedWrong` | error | `_DT_Fixed_Wrong` | a coding breaks `fixedUri`/`fixedCode` on the fixed slice | 20 |
| `err:match>1` | error | `Validation_VAL_Profile_MatchMultiple` | one CodeableConcept matches both slices | 8 |
| `err:sliceMissing` | error | `Validation_VAL_Profile_Minimum_SLICE` | a required slice has no matching element | 42 |
| `err:minUnmet` | error | `Validation_VAL_Profile_Minimum` | `Observation.category` min 2 not met | 16 |
| `warn:noSystem` | warning | `Coding_has_no_system__cannot_validate` | coding has no system, so it cannot be validated | 4 |
| `warn:noCode` | warning | `NO_CODE_PROVIDED_VERSION` | no code supplied | 8 |

`err:fixedWrong` occurs only in the two original columns, and it is the entire difference on
cases 04, 05 and 06, which go from one or two errors to clean. Apart from case 03, where the
original carries two extra errors, the replacement columns are otherwise identical to the
original columns. Cases 10, 11 and img-09 are flat across all four arms: a half-supplied coding
defeats both designs identically, so they discriminate nothing between the designs.

Every warning in the run is by construction — the half-supplied codings of cases 10, 11 and
img-09. No warning distinguishes the two designs; the entire signal is at `err:`.

No diagnostic at any severity, in any arm, cites either profile-bound AU category value set.

## Findings

**1. The replacement fixes the reported defect, and the defect was real.**

Cases 04, 05 and 06 (pathology) and 04 and 05 (imaging) fail on the original and pass on the
replacement. They are the whole of the 5-case gap between the two base columns; nothing else
moved. The message text shows the mechanism:

> `Observation.category[0].coding[1].code` — Value is `'exam'` but is fixed to `'laboratory'`
> in the profile `…au-pathologyresult-test-original|7.0.0-ci-build#Observation.category:lab.coding.code`

This is the slice-matching asymmetry. The slice matches on the strength of `coding[0]`, and
`fixedCode`/`fixedUri` on `lab.coding.code` and `lab.coding.system` are then applied to **every**
coding in that CodeableConcept — so any additional coding errors, whatever it is and wherever
it sits. Case 05 proves it is position-independent; case 06 produces two errors for a single
SNOMED translation, one for system and one for code. `patternCodeableConcept` has no such
property, which is why the replacement passes all five.

All 20 `_DT_Fixed_Wrong` errors in the run fall in the two original arms. The replacement
produces none.

**2. Nothing regresses.** Every case the original passes, the replacement passes. The
replacement column dominates the original column outright, at every severity: there is no
case where the replacement reports more of anything than the original.

**3. Case 03 is pre-existing, not introduced.** `Element matches more than one slice —
lab, specificDiscipline` fires identically in all four arms, including both original arms.
Carrying both concepts as two codings inside one CodeableConcept is ambiguous under either
design. The original is in fact worse: it emits a pair of fixed-value errors on top of the
multi-slice match, because the second coding is measured against the fixed slice it also
matched (3 errors vs the replacement's 1). Still unresolved, and a candidate for a `coding`
discriminator or closed/ordered slicing — but it is not a consequence of FHIR-58193.

**4. Neither design flags a code outside the profile's bound value set.**

Pathology 07 and imaging 06 carry a real code under the correct code system that is **not** a
member of the bound NCTS value set. **Zero diagnostics in the entire run — at any severity, in
any arm — cite `pathology-diagnostic-service-category-1` or
`imaging-anatomic-region-of-interest-1`.** The original's `extensible` binding does not reach
them; the replacement's `required` binding does not either, because it is consumed as the
discriminator, where a non-member simply means the slice did not match. The sole arm that says
anything is replacement+mandatory, and it reports `slice MISSING`, which misdescribes the
problem: the author did supply a discipline, they supplied an unlisted one.

These cases do carry one `information` diagnostic, and it is easy to misread as the binding
working. It is not:

> `Observation.category[1]` — None of the codings provided are in the value set
> 'Observation Category Codes' (`http://hl7.org/fhir/ValueSet/observation-category|4.0.1`),
> and a coding is recommended to come from this value set (codes = `…v2-0074#RAD`)

That is R4's inherited **preferred** binding on `Observation.category`, not the AU binding, and
it fires for *every* second category in both designs — including case 02, the intended valid
shape, with a code (`CH`) that is a perfectly good value set member. So it carries no signal
about discipline validity at all. All 68 instances of it are this message.

This is not an argument against the change — the two designs are equally weak here — but if
rejecting unlisted discipline/region codes matters, neither binding achieves it and a separate
constraint is needed.

**5. The slices are provably live.** Each mandatory arm diverges from its own base arm on
cases 01, 08 and 09 (and 06/07 for the replacement), so the discrimination mechanism is being
evaluated rather than silently matching nothing. For the replacement this is the specific
evidence that the `$this memberOf '<value set>'` discriminator functions.

## Reading the results

Confirm `qa-txservers.html` lists `tx.hl7.org.au` **before** interpreting anything. Without AU
routing the bound value sets are unresolvable, every discipline/region category reports
`does not match any known slice`, and the run is void regardless of whether the profiles are
correct. A build on 26 Nov initially appeared to condemn the replacement for exactly this
reason: IG Publisher 3.0.2 made `-tx` suppress the terminology ecosystem unless `-ecosystem`
was also passed, and build.fhir.org passes `-tx`. Fixed upstream by 3.0.4.

Severity matters as much as presence. A `pass` in the verdict tables means no diagnostic above
`information`, and three separate `information`-level messages fire on category paths in all
four arms; none of them indicates a profile binding was checked. Read the verdict table and the
severity table together, and treat any claim that a binding "works" as unproven unless a
diagnostic actually names that value set.
