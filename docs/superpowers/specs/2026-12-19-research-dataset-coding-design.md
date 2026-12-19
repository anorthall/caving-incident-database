# Research Datasets: Coding CIDB Incidents Against an External Codebook

**Date:** 2026-12-19
**Status:** Draft. Decisions in [section 9](#9-open-decisions) are not yet confirmed.
**Scope:** Backend models, a coding pipeline, an exporter and a sharing procedure. No change
to public pages or to existing incident data.

## 1. Purpose

A researcher at EKU has drafted a codebook for epidemiological analysis of *American Caving
Accidents* (ACA): the Google Sheet "ACA - Template Suggestion". CIDB holds the ACA text. This
design produces a dataset in the codebook's shape from CIDB, with four requirements:

1. **Non-destructive.** No existing incident, person, cave or tag row is modified.
2. **Reusable.** A second codebook, or a revised version of this one, is a new definition
   file, not new pipeline code.
3. **Fits the spreadsheet.** Output columns match the codebook's headers and allowed values.
4. **Shareable.** The result reaches the researcher as a dated, self-describing snapshot.

## 2. What was inspected

| Source | Finding |
| --- | --- |
| Template, tab `Ind Data` | 48 variables, one row per caver |
| Template, tab `Grp Data` | 33 variables, one row per incident |
| Template, tab `Sheet4` | The `Ind Data` variables as a header row (49 headers, columns B to AX, with `Name` repeated), no data rows |
| Template, tab `General Notes` | Draft severity scale (High / Med / Low), keyword bank |
| Drive sheet "CIDB 2026-09-17" | Full CIDB export: 55 columns, 2,742 sheet rows including the header |
| `cidb/src/incidents/models/` | `Incident`, `IncidentPerson`, `Person`, `Cave`, `Location`, `Tag`, `Injury`, `Publication`, `SourceExtract` |
| `cidb/src/incidents/operations/` | `DataOperation` LLM pipeline |
| `cidb/src/incidents/exports/` | `IncidentExportRow`, CSV and JSON writers |

Not measured: how many incidents have a person, a gender, a time or a county recorded. The
first 39 export rows include 6 incidents with zero persons and none with a recorded injury,
so these fields are sparse, but the exact counts need a query against production.

## 3. Architectural concerns

1. **The existing `DataOperation` pipeline is the wrong home.** It writes results onto the
   `Incident` and saves it (`run_data_operations.py`, `incident.asave()`), keeping only an
   old/new string pair in `DataOperationLog`. That is destructive by design. Codebook values
   need their own tables.
2. **Most of the codebook is not in CIDB.** Of 48 individual-level variables, 8 map directly
   to stored fields (section 5). The rest are judgements about the narrative ("Was exhaustion
   a factor") and must be coded from the report text by an LLM or a person.
3. **LLM-coded values will be used for research.** Every coded value therefore carries the
   supporting quote from the report, the model, the prompt version and the codebook version,
   and a sample is checked against human coding before the full run is shared.
4. **The template is a draft, not a schema.** Problems that must be settled with its author
   before coding starts:
   - Duplicate variables: `Name` (three times in `Sheet4`), `Length of time in cave` (twice),
     `Vertical caving (yes/no)` (twice).
   - `Injury type` has no description or allowed values and sits beside `Type of injury`.
   - Allowed values are open in places: `???` for both duration variables, `etc.` in several
     category lists, `Ind` as the response for `Exhaustion` and `Substance use involved`.
   - "Don't know" is spelled four ways: `Unknown`, `Unclear`, `NA`, `UnclearNA`.
   - `Trespassing` on `Ind Data` carries the description of `Grotto Affiliation`.
   - `Sheet4` omits the group-only variables `weather conditions` and `Lessons learned`.
5. **CIDB titles and summaries are AI-generated.** The codebook's `Title` is "the actual
   title of the rescue in the periodical". `Incident.title` comes from the `generate_titles`
   operation, so it cannot fill that column. The original heading has to be read from
   `SourceExtract.content`.
6. **Placeholder dates.** Incident 11645, published in ACA 1967-1970, has the date `1900`.
   `Date of rescue` must be emitted blank or partial for such rows, never as a 1900 date.
7. **Named individuals.** Rows name real people, including children and the dead. The
   template itself says "recommend censoring long term". Names are needed for the working
   copy and should be absent from anything published.
8. **Model quality.** Existing operations hardcode `openai:gpt-4o-mini`. Coding 40-odd
   variables per incident with evidence is a harder task; the model is a per-run setting.

## 4. Approaches considered

| | Approach | Verdict |
| --- | --- | --- |
| A | One-off script: export CSV, code it outside CIDB, paste into the sheet | Fast, but not reusable and leaves no provenance |
| B | Add ~45 columns to `Incident` and `IncidentPerson`, fill with a `DataOperation` | Destructive, couples the core schema to one researcher's draft |
| C | Codebook as data, coded values in separate versioned tables, generic exporter | **Recommended.** Meets all four requirements |

## 5. Design (approach C)

New package `cidb/src/incidents/datasets/`.

### 5.1 Codebook definition

One file per codebook version, e.g. `codebooks/aca_epi_v1.py`, declaring a list of variables:

| Field | Meaning |
| --- | --- |
| `key` | Stable identifier, e.g. `water_involved` |
| `header` | Exact column header in the spreadsheet |
| `level` | `individual` or `group` |
| `kind` | `enum`, `multi_enum`, `number`, `date`, `text` |
| `choices` | Allowed values for enums |
| `source` | `direct` (computed from CIDB fields) or `coded` (LLM or human) |
| `guidance` | The template's description and notes, passed to the coder |

Direct variables name a small typed function over the incident. Coded variables need nothing
but the declaration. A second codebook is a second file.

Direct mappings for this codebook:

| Template variable | CIDB source |
| --- | --- |
| Name | `Person.name` |
| Age | `IncidentPerson.age_at_incident` |
| Date of rescue | `Incident.date`, to its stored precision |
| State | `Location.state_text`, converted to its abbreviation (see 5.6, finding 3) |
| Cave Name | `Cave.name` |
| Country | `Location.country_text` |
| NSS Reference | `Publication.title` |
| Title | Heading parsed from `SourceExtract.content` |

Stored but sparse, used as a starting value the coder may fill in: Sex (`Person.gender`),
Time of day (`Incident.time`), County (`Location.region_text`), Number of cavers (count of
`IncidentPerson`, which counts only named people).

### 5.2 Storage

Three new tables. Nothing existing is altered.

- `CodingRun`: codebook slug and version, model, prompt hash, started and finished times.
- `IncidentCoding`: `run` FK, `incident` FK, `status`, `group_values` JSON, `error`. Unique on
  `(run, incident)`.
- `IndividualCoding`: `incident_coding` FK, nullable `incident_person` FK, `label`, `values`
  JSON.

Each stored value is `{value, evidence, origin}` where `origin` is `direct`, `llm` or `human`.
`IndividualCoding.incident_person` is nullable because reports describe people CIDB has no
`Person` for ("a 16-year-old boy"); the coder lists them without creating `Person` rows.

A rerun is a new `CodingRun`. Old runs stay queryable, so two versions can be compared and
any shared snapshot can be reproduced.

### 5.3 Coding

Management command `code_dataset --codebook aca_epi --version 1 [--incident-ids] [--limit]
[--dry-run] [--concurrency]`.

Per incident: compute direct values, then make one pydantic-ai call whose output model is
generated from the codebook's coded variables, for the group and for each individual. Input
is the original extract text plus `report` and `analysis`. Values outside `choices` are
rejected and recorded as errors. The command skips incidents already coded in the run, so it
can be stopped and resumed.

Selection: incidents whose publication is an ACA issue, excluding non-primary members of
confirmed duplicate groups.

### 5.4 Export

`datasets/export.py` turns a `CodingRun` into tabs, reusing `neutralise_formula` from
`exports/writers.py`:

| Tab | Rows | Columns |
| --- | --- | --- |
| Individuals | One per caver | `incident_id`, then the template's individual headers in `Sheet4` order |
| Groups | One per incident | `incident_id`, then the template's group headers |
| Evidence | One per coded value | `incident_id`, person, variable, value, quote |
| Codebook | One per variable | Header, description, allowed values, direct or coded |
| About | | Run id, date, model, codebook version, incident count, known limits |

Output formats: XLSX file and CSV per tab. `incident_id` is added so every row links back to
`/incidents/{id}`.

### 5.5 Sharing

1. Export the run to XLSX.
2. Create a new Google Sheet in the owner's Drive named with the run date, and share it with
   the researcher. The researcher's template is left untouched.
3. Each later run is a new dated sheet, so analyses can cite a fixed snapshot.
4. Later, optional: a names-removed copy in the public `caving-incident-reports` S3 bucket
   and on the roadmap's datasets page.

### 5.6 How an incident fits the template

**Reading of the template.** It describes two linked tables. `Grp Data` is one row per
incident; `Ind Data` is one row per caver in the party, repeating the incident's scene
columns. `Sheet4` is the `Ind Data` variables turned into a header row ready for data entry.
The `Section` column orders the variables as an exposure-to-outcome study: scene description
(who, where, when), risk factors (what was present beforehand), rescue description (what
happened to the person), reflection, reference. `General Notes` adds a severity grade (High /
Med / Low) to be derived from the outcome columns, and a keyword bank of themes noticed while
reading. The "Data set generator description" link (nature.com) could not be opened from this
environment and is not interpreted here.

**Worked example.** The ACA 1967-1970 report "Youth stranded during descent at Papoose Cave"
(row 11 of the "CIDB 2026-09-17" export), coded by hand from its report and analysis text:

| Variable | Group row | Basis |
| --- | --- | --- |
| State / Cave Name / Country | ID / Papoose Cave / US | CIDB fields |
| County | blank | Not stored; needs a cave-to-county lookup |
| Time of day | Afternoon | "reached the 40 foot pit at about 2:30 p.m." |
| Number of cavers | 2 | "Jerry Thornton (25) and a 13 year old companion" |
| Water involved | Yes | "waterfall running at higher than normal flow" |
| Lost | No | Location known throughout |
| Appropriate PPE (lack contributed) | Yes | "cotton instead of wool clothing. cowboy boots, and a metal hard hat without chin strap" |
| Equipment issue | No | No failure described |
| Group experience | Mixed | "Thornton had moderate caving experience, Joel was a novice" |
| Activity | Recreational | "visited Papoose Cave" |
| Grotto affiliation | Unclear | Stated only for the rescuers |
| Trespassing, Substance use | Unclear | Not mentioned |
| Cave diving, Cave instability | No | Not that kind of incident |
| Vertical caving / Type of caving | Yes / Vertical | 40 foot pit descended by ladder |
| Weather conditions | Not described | |
| Time to extraction | About 9 hours | 3 p.m. to "All were out by midnight" |
| Injuries / Death | No / No | "extremely cold", no injury reported |
| Medical care, EMS evacuation | Unknown / No | Rescue was by cavers |
| Rescuer | NSS (Cascade and Xandu Grottos) | Stated |
| Lessons learned | The `analysis` field verbatim | |
| NSS Reference | ACA 1967-1970 | `Publication.title` |

Individual rows: Joel (13, novice, hypothermia Yes, rescued by NSS cavers) and Jerry Thornton
(25, moderate experience, hypothermia No, left under his own power).

**Findings from the example.**

1. **CIDB's person list is not the party.** CIDB lists three people on this incident: Joel,
   Thornton and David Mischke. Mischke is the report's source, not a caver present at the
   start. The Oklahoma row beside it lists Tom Schriever, also the source, while the report
   says there were four cavers. Each `IncidentPerson` therefore needs a coded role (party
   member, rescuer, reporter), and `Number of cavers` must be coded from the text, not counted.
2. **The `analysis` field is `Lessons learned`.** It maps directly, with no coding.
3. **`canonical_area` cannot supply State.** The three export rows inspected (Idaho,
   Oklahoma, Pennsylvania) all carry canonical state "Georgia". `state_text` is correct.
4. **CIDB tags are a first pass at the risk factors.** This incident's tags are `Hypothermia`,
   `Stuck`, `Difficulty on Ladder`, `Cave`. Tags seen in the export line up with the keyword
   bank and several template variables:

   | Tag | Template variable |
   | --- | --- |
   | Hypothermia | hypothermia |
   | Lost | Lost |
   | Flooding | Water involved |
   | Rockfall | Environment of the cave (cave instability) |
   | Equipment problems | Equipment issue |
   | Cave Diving | Cave Diving |
   | Difficulty on Rope, Difficulty on Ladder | Vertical caving |
   | Caver Fall | Gravity |
   | Drowning | Death of a caver |
   | Injury | No injuries |

   A tag supports a "Yes". Absence of a tag does not support a "No".
5. **"No" and "Unknown" need a rule.** Reports almost never state that something was absent.
   Proposed rule: "No" when the text rules it out or the factor plainly does not apply;
   "Unknown" when the text is silent on something that could have been present. The template
   notes for substance use say "the yes's here matter more than the nos".
6. **`Appropriate PPE` points opposite ways on the two tabs.** On `Ind Data`, Yes means the
   caver had it. On `Grp Data`, Yes means the lack of it contributed.
7. **Durations are codable as hours** when the report gives clock times, as here. Otherwise
   blank.
8. **Most individual rows will be nearly empty.** Thornton's row is "No" or "NA" throughout.
   An added `Affected` column (was this person the one injured, stuck or rescued) lets the
   analysis filter to the people the outcome columns describe.
9. **Severity can be derived, not coded.** High if `Death of a caver` is Yes; Low if nobody
   was injured or the party self-rescued; Med otherwise. This example grades Low on injuries
   but involved a 9-hour rescue, which is the kind of case the template's open question
   ("Would breaking apart the types of rescues help?") is about.

**Fill tiers for the 48 individual and 33 group variables.**

| Tier | How filled | Examples |
| --- | --- | --- |
| Direct | Read from CIDB | Cave, State, Country, Name, Age, NSS Reference, Lessons learned |
| Hinted | Tag supplies a starting "Yes", confirmed from text | Hypothermia, Lost, Water, Cave Diving, Vertical |
| Coded | Read from report text only | Experience, Activity, PPE, Substance use, Rescuer, Medical care, Body parts, durations |
| Derived | Computed from other columns | Severity, No injuries |
| External | Needs data outside CIDB | County |

## 6. Validation

1. Agree the frozen codebook with the researcher (section 3, item 4).
2. Pilot: code 50 incidents spread across decades.
3. The researcher codes the same 50 by hand without seeing the LLM output.
4. Compare per variable: the share of rows where both agree. Variables with poor agreement
   get clearer guidance or are dropped from the automated set and left for human coding.
5. Full run only after the pilot is accepted. Pilot results go in the About tab.

## 7. Phases

| Phase | Delivers | Needs LLM |
| --- | --- | --- |
| 0 | Frozen codebook agreed with the researcher | No |
| 1 | Codebook loader, three tables, direct mappings, exporter. A sheet with direct columns filled and coded columns blank | No |
| 2 | Coding command, pilot of 50, agreement report | Yes |
| 3 | Full run, dated Google Sheet shared | Yes |
| 4 | Human corrections in the editor, names-removed public snapshot | No |

Each phase merges on its own. Phase 1 already gives the researcher something to react to.

## 8. Testing

- Codebook loader: duplicate keys and enum values outside `choices` are rejected.
- Direct mappings: one test per mapping, including the 1900 placeholder date.
- Coding: a stub model, asserting storage shape, resume behaviour and rejection of invalid
  values.
- Export: column order pinned against the codebook; formula neutralisation.
- A test asserting that coding an incident leaves its `updated_at` unchanged.

## 9. Open decisions

| # | Question | Recommendation |
| --- | --- | --- |
| 1 | Is "ACA - Template Suggestion" the intended spreadsheet? | Assumed yes |
| 2 | Output shape: separate Individuals and Groups tabs, or one wide sheet like `Sheet4` | Separate tabs, as `Ind Data` and `Grp Data` define them |
| 3 | Who freezes the codebook | The researcher, from a list of the section 3 issues |
| 4 | Which model codes the incidents | Decide after the pilot compares two |
| 5 | Names in the shared sheet | Keep in the private working sheet, remove from anything public |
| 6 | Include "Migrated Incidents (No Original Publication)" | Exclude; they have no NSS reference |
| 7 | Non-US incidents | Include, with Country filled, and let the researcher filter |
