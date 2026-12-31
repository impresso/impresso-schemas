# Session Summaries

## 2026-08-18

### Repository structure and validation groundwork

- Established the versioned `json/impresso-2/` namespace while preserving all
  legacy schema paths and `$id` URIs.
- Organised Impresso 2 schemas by lifecycle area:
  - `data-preparation/`
  - `text-processing/` — renamed from `text-preprocessing/`
  - `semantic-enrichment/`
  - `solr-indexing/`
  - `web-app/`
  - `common/` for cross-lifecycle reusable definitions.
- Examples mirror the Impresso 2 schema hierarchy.
- Validation covers schema meta-validation, `$id`/path consistency, local
  `$ref` resolution, and registered examples for legacy and Impresso 2 schemas.

### Documentation

- Updated the README with:
  - lifecycle-oriented repository layout and schema catalogue;
  - data-phase Mermaid diagram;
  - revised project introduction;
  - related Impresso publications with linked titles and expandable BibTeX;
  - common-schema placement and naming rules.
- Updated `AGENT.md`, `.github/copilot-instructions.md`,
  `SCHEMA_CONVENTIONS.md`, migration mapping, and refactor guidance.
- Documented the conventions:
  - `json/impresso-2/common/` is only for definitions shared across lifecycle
    areas;
  - `<lifecycle-area>/common/` is for fragments reused only within one
    lifecycle area;
  - `<concept>.vN.schema.json` for standalone definitions;
  - `<concept>.part.vN.schema.json` for object fragments composed using
    `allOf`;
  - no `shared` filename prefix.

### Shared content-item ID fragment

- Replaced the initial scalar approach with the object fragment:

  `json/impresso-2/common/content-item-id.part.v1.schema.json`

- It centrally defines the `ci_id` property name, description, canonical CI
  pattern, and examples, including a two-letter edition identifier:
  - `GDL-1900-01-02-a-i0001`
  - `GDL-1900-01-02-ab-i0001`
- Updated 12 schemas to reference the fragment through `allOf`.
- Standardised relevant copied Impresso 2 fields from `id` to `ci_id`:
  - rebuilt paper and audio content items;
  - language identification;
  - spaCy linguistic annotation.
- Preserved `ci_id` as a local required field in every consumer.
- Corrected the OCR QA example from `ci_ref` to `ci_id` and registered it in
  example validation.
- Did not modify the chunk or sentence embedding schemas, as they are expected
  to disappear.

### Shared model ID fragment

- Added:

  `json/impresso-2/common/model-id.part.v1.schema.json`

- Updated six consumers to compose it through `allOf`:
  - linguistic processing;
  - document embeddings;
  - named entities;
  - image classification;
  - image embeddings;
  - topic assignment.
- Removed their local `model_id` definitions.
- Preserved requirement status:
  - required: document embeddings, entities, image classification, image
    embeddings;
  - optional: linguistic processing and topic assignment.
- Left chunk and sentence embedding schemas untouched.

A fuller `model_id` description was proposed but not yet copied into the
fragment:

```json
"description": "Identifier of the model or processing system that produced this output. It should include distinguishing information such as the model name, version, language, and relevant configuration, enabling transparency and traceability across processing runs.",
"examples": [
  "spacy@3.6.1:de_core_news_md@3.6.0:sentencizer|tok2vec|tagger|morphologizer|lemmatizer|attribute_ruler|ner"
]
```

### Verification and caveats

- After the content-item ID work: `make tests` — 212 passed.
- After adding the model-ID fragment: `make tests` — 214 passed.
- `git diff --check` passes.
- No commits or pushes were performed by the assistant; commits are managed by
  the user.
- `make format-check` could not run in this shell because `prettier` was
  unavailable.
- The documentation generator runs, but Markdown lint has pre-existing
  generator-related issues (heading, long-line, and older convention-file lint
  findings).

## 2026-09-06

### Documentation pipeline refactoring (unmaterialized docs & GitHub Pages site)

- Refactored the documentation build and publishing pipeline to stop checking generated Markdown (`docs/`) into git:
  - Updated `.github/workflows/docs.yml` to trigger on PRs targeting `master` (for build validation) while restricting deployment and GitHub Pages artifact uploads to pushes on `master`.
  - Updated `Makefile` doc targets to generate full indices needed for mapping schema IDs.
  - Rewrote `scripts/build_docs_site.sh`:
    - Parallelized pandoc conversion with `xargs -0 -n 1 -P "$NUM_PROCS"`, drastically reducing build times (~18s down from ~1m40s).
    - Replaced stem-based filename matching with an exact lookup map parsed directly from `@adobe/jsonschema2md`'s index table, eliminating collisions across similarly named schemas (e.g. `content-item.root.*`, `sem.root.*`).
    - Redesigned `index.html` with a clean, structured portal featuring schemas organized by lifecycle area (Impresso 2 Data Preparation, Text Processing, Semantic Enrichment, Solr Indexing, Common, and Legacy schemas) and collapsible detailed fragment links.
  - Cleaned up `README.md` to remove 74 individual per-property HTML links in favor of pointing directly to the documentation portal (<https://impresso.github.io/impresso-schemas/>) while keeping schema links pointing to repository JSON files.
  - Renamed `AGENT.md` to `AGENTS.md` and updated guidance and copilot instructions to document that `docs/` is gitignored and published by CI.

### Stacked-branch merge conflict resolution

- Merged `86-organize-json-schemas-by-data-phase` into `agents/remove-md-docs-materialization`.
- Resolved all merge conflicts by keeping this branch's side for the conflicted generated-doc files under `docs/impresso-2/`, preserving the unmaterialized-docs approach.
- Validation after the merge:
  - `make tests` fails in `tests/test_schema_examples.py` for `entities-nel.example0` and `entities-nel.example1`, which no longer satisfy `json/impresso-2/semantic-enrichment/entities/entities-nel.v1.schema.json` from the merged base branch.
  - `make format-check` fails on 23 pre-existing JSON/example files brought in by the merged base branch that Prettier reports as needing formatting.

### Session closeout

- Kept only the merge-conflict resolution work after follow-up user guidance; later review-driven schema, example, README, and test edits were reverted.

### Generated documentation cleanup

- Removed the seven tracked Markdown artifacts from `docs/impresso-2/`.
- Removed the two README links that referred directly to generated Markdown.
- Confirmed `docs/` contains no Markdown files and no specific deleted-doc references remain.
- `make tests` could not run because `pytest` and `jsonschema` are not installed in the active shell environment.

## 2026-09-23

### Document embedding schema description review

- Updated `json/impresso-2/semantic-enrichment/document-embeddings/embeddings-docs.v1.schema.json`.
- Renamed the schema title to `Document Embedding` and clarified the root and property descriptions.
- Removed the redundant `oneOf` branches and restricted `embedding` to a one-dimensional numeric array.
- Documented that `size` must equal the number of values in `embedding`; this cross-property equality cannot be enforced dynamically by JSON Schema.
- JSON syntax validation and `git diff --check` passed.

### Image embedding schema description review

- Updated `json/impresso-2/semantic-enrichment/image-embeddings/image-embeddings.v1.schema.json`.
- Renamed the schema title to `Image Embedding` and clarified the root and property descriptions.
- Removed the redundant `oneOf` wrapper and restricted `embedding` to a one-dimensional numeric array.
- Documented that `size` must equal the number of values in `embedding`; this cross-property equality cannot be enforced dynamically by JSON Schema.
- JSON syntax validation and `git diff --check` passed.

## 2026-10-06

### Repository orientation for entity and mention schema revision

- Read the repository overview, schema conventions, Solr documentation, common-schema register excerpts, and Solr consolidation-plan context.
- Inspected existing entity and aggregate-mention v1/v2 contracts, the ordinary-mention specialization, the separate entity-profile embedding contract, and example-test registrations.
- Identified stale Solr README paths and descriptions; used actual schema files to distinguish current contracts from historical documentation and proposed work.
- No schemas changed. Tests were not run for this documentation review. The new entity/mention version remains to be specified.

### Paper CI v2 example

- Copied the existing paper example to `ci_paper.v2.example.json`, preserving unrelated values and replacing legacy mention fields with ordered offsets, surfaces, null entity links, deterministic aggregate IDs, and 0-1 confidence payloads.
- Registered the example against the paper v2 root. Verified body spans, positional alignment, aggregate hashes, and isolated entity/mention fragment validation.
- Project `.venv` provides pytest and jsonschema. Targeted paper example tests: v1 passed; v2 failed because `additionalProperties: false` in the entity/mention fragment rejects unrelated CI fields during composition.
- Left schema changes pending user review, following the requested step-by-step workflow. Previous advice that closing the fragment would work with a permissive caller was incorrect.

### IML issue draft for ordered mentions

- User removed the fragment's `additionalProperties: false` and reported passing tests.
- Added `IML-ORDERED-MENTIONS-ISSUE.md` for a future middle-layer GitHub issue, documenting field names, JSON decoding, body offsets, alignment, NIL handling, and acceptance criteria.
- Documentation-only change; checked diff whitespace. No GitHub issue was opened.

### Shorter CI mention field names

- Renamed the four approved field families across all five types in the dedicated CI fragment: `mention_surfaces_json_plain`, `mention_offsets_json_plain`, `mention_qids_json_plain`, and `mention_ner_conf_dpfs`.
- Updated the corresponding paper v2 example without changing its values or serialization.
- Focused paper example tests: 2 passed. Diff whitespace check passed.
- The IML issue draft still uses the previous names and needs a corresponding documentation update.

### IML issue draft naming update

- Updated the issue draft's mappings, JSON examples, JavaScript decoder, and confidence-field reference to the four approved shorter names.
- Clarified that ordering remains contractual despite removing `ordered` from field names. Checked for stale names and diff whitespace; no schema changes.

## 2026-10-09

### Entity v3 language-specific labels

- Replaced the fixed `label_fr_s`, `label_de_s`, and `label_en_s` property definitions with a `patternProperties` rule allowing `en`, `fr`, `de`, `it`, `es`, `pt`, `nl`, `lb`, `rm`, and `ca`.
- Removed the example's `label_other_s` field, which is not in the supported language list.
- Targeted entity v3 schema/example tests passed. Prettier formatting could not be checked because `prettier` is unavailable.
- Updated the TypeScript content-item example with optional `section_id_s` and German `section_title_txt_de` values. Its targeted example validation passed.

### Solr indexing README refresh

- Replaced the importer-era README with the current lifecycle context, versioned schema inventory, actual root composition, entity/mention contracts, validation boundaries, and repository commands.
- Corrected collection mappings and example coverage; documented serialized CI mention fields and the limits of additional-property checks under composition.
- Verified all 28 local Markdown links; the documented Solr example selection passed (18 tests). Diff whitespace check passed. No schema or example files changed.

### Title-scoped entity mentions

- Added optional title-scoped counterparts for all six annotation properties in each of the `pers`, `loc`, `org`, `pressagency`, and `radiostation` families.
- Updated the fragment description and field documentation to distinguish title-relative offsets from body-relative offsets.
- Draft 2020-12 schema validation, title-property optionality/shape checks, and the consuming paper v2 example passed.

### Entity/mention contract wording and presence-scope examples

- Completed v3 root, count, payload, identity, ordinary type-tie and scope-presence descriptions; clarified CI body/title coordinate targets and known source-spacing diagnostics.
- Added body presence scope to the existing entity/ordinary-mention examples; retained existing required lists and validation shapes.
- Prepared against local 01a6653 (68e823c changes only the image embedding schema); no image schema or importer changes.
- make tests-imp2: passed.
- make format-check: failed/unavailable.
- git diff: passed.
- Prepared schemas/examples and positive/negative presence-scope vectors passed local-only prevalidation. See the indexer implementation plan for remaining decisions, fixture additions and deferred offset recomputation. User will review and commit; no commit created.


## 2026-10-09 — M0 shared mention and entity-count contract descriptions

- Reviewed committed baseline 23b9e0564ee57f08e31a6356a0cf8e4b8c8b72f9: dedicated media mention schema removed; v3 mention examples retain correct deterministic IDs.
- Updated titles/descriptions in entity-type.v2, entities-nel.v2 and shared mention v3 for ordinary plus fine media-source types; retained coarse type_ner_original semantics and all structural validation constraints.
- Documented entity unique linked-span identity (CI, text part, start, end, QID), cross-source/type deduplication, overlapping per-type evidence, media-first type selection, within-media frequency and pressagency-over-radiostation ties.
- Corrected the duplicate mention example test registration to exercise sem_mentions2.v3.example.json (Radio Suisse).
- Verification: 211 Impresso 2 tests passed, 82 deselected; git diff --check passed; comparison against HEAD confirms four schema edits change only title/description values. Prettier is unavailable, so its formatting check was not run.
- Existing SESSION_SUMMARY.md edits and unrelated files were preserved. No schema commit, indexer implementation, submodule update, generation, upload, service access or deployment was performed.
- Remaining M0 work includes registered input-v2 examples/tests, a pressagency shared-v3 example, the previously noted default-label wording cleanup, final schema commit/pin review and raw-input adapter boundaries. Real media producer fixtures remain unavailable.
- Suggested commit message for this scoped change: docs(schema): clarify shared mention types and entity span counts


## 2026-10-20 — Reviewed CI language contract transposed from indexing checkout

- Copied the independently reviewed transcript v2 and paper/audio v3 schemas,
  Portuguese examples, focused regression test, example registrations and
  Solr-indexing README from the impresso-pyindexing schema working tree. All eight
  files are byte-identical to that reviewed source; published predecessors remain
  unchanged. Portuguese body acceptance and generic section-title string typing
  are the only transcript contract additions.
- Full offline schema suite: 308 passed, using the indexing checkout's Python
  environment with bytecode and pytest cache disabled. No services contacted.
- Existing session notes and unrelated work preserved. Branch remains
  feature/solr-entity-mention-updated-representation; no commit, staging or push.
- The reviewed source already includes a dependency-closure documentation preview.
  Prettier availability is reported separately; no dependencies installed.
- Next: user commits/publishes this schema change, then pins its commit in
  impresso-pyindexing before deployment and fresh BCUL generation.
- Prettier is unavailable; its formatting check was not run.


## 2026-10-20 — CI README current entry points

- Updated the Solr-indexing table to identify paper/audio v3 as current, with
  v1/v2 historical and image v1 unchanged. Clarified transcript and enrichment
  composition and included the registered v3 examples in the example inventory.
- The schema submodule and standalone schema checkout READMEs match byte-for-byte.
  CI links and v3 example registrations checked; diff whitespace passed.
  One pre-existing unrelated media-source mention link remains broken.
  Documentation-only update; no tests rerun, staging or commit.


## 2026-10-20 — Correct entitySuggest schema description

- Documented importer-generated suggestion labels, default-first exact-string deduplication, removal of suggestion copy rules, and client grouping/default-label display.
- Kept the field optional for historical compatibility; validation rules, schema identity and examples are unchanged.
- Verification: JSON parsing passed; structural comparison confirmed only the property description changed. No commit, schema publication or submodule pin update performed.


## 2026-10-21 — Repository organisation transition assessment

- Reviewed the team discussion against local schema conventions, namespace layout,
  versioned Solr composition, test discovery, documentation workflow, branch refs,
  and the indexing checkout's pinned-submodule schema registry. Checked the live
  GitHub branch listing and official JSON Schema identification/reference guidance.
- Recommended develop/master environment baselines, a production-contract inventory
  before promotion, explicit root-contract selections, and deployment pins to a
  complete schema revision. Preserve published legacy paths and existing versions;
  defer directory renaming and any alternative versioning policy to a separate change.
- Identified absolute-reference resolution and public-API JSON test coverage as
  transition checks; the current documentation workflow targets master only.
- Advisory review only: no branches, schemas, deployment settings, commits or remote
  resources changed. No tests run. Existing working-tree changes preserved.
- Remaining work: owners confirm the actual dev/prod contract selections and
  deployed revisions before implementing the migration and release workflow.

## 2026-10-21 — Solr README representation alignment

- Added a compatibility matrix distinguishing the previous entity/mention representation from the QID-based entity and surface/type mention representation; clarified that CI v2 and v3 both use the new representation.
- Documented body/title field families and shared mentions v3 coverage of all five types; removed the obsolete separate media-source schema link and clarified example selection and deployment terminology.
- Verification: all README local links resolve; git diff --check passed. Documentation-only change; schema tests were not rerun.
- Stopped for user review before schema description changes or further alignment. No schema, example, branch, or merge changes made.

## 2026-10-21 — Align ready Solr contracts to the v3 baseline

- Added 15 v3 schemas: 11 CI fragments, the image root, and topic, text-reuse cluster, and word-embedding roots. Updated existing paper/audio v3 roots to use v3 Solr dependencies. Preserved older versions and external shared vocabulary versions; passages and entity profiles remain pending.
- Added five example registrations using existing fixtures and a dependency-closure regression check for the eight baseline roots. Updated the Solr README to distinguish this migration baseline from future independent contract versions.
- Verification: make tests passed (82 legacy and 262 Impresso 2 tests). All 15 copies match their source contracts after ID/reference substitution; README local links resolve; git diff --check passed.
- Environment caveats: make format-check could not run because Prettier is absent. make documentation-imp2 generated docs but failed markdownlint MD033 on the existing <digest> text in generated docs/impresso-2/sem-1.md. Generated docs are ignored.
- No commit, staging, push, or importer edits performed. Existing staged user changes preserved. Self-contained export preview was not regenerated in this step.

## 2026-10-21 — Consolidate baseline integrity test

- Moved the v3 dependency check into tests/test_schema_integrity.py, reusing its existing imports and reference traversal helper. Removed the separate test_solr_v3_baseline.py file; test behavior is unchanged.
- Verification: all 237 integrity tests passed; git diff --check passed. No commit or push.

## 2026-10-21 — Restore IML-owned public API schemas

- Restored EntityDetails.json, ContentItemSemanticEnrichments.json and ContentItemText.json from 86-organize-json-schemas-by-data-phase in the working tree. Public API edits are deferred to IML ownership.
- Prepared an inline IML request for radio-station support and review of item-type aliases, including the ambiguous ent meaning.
- Verification: all three files match the integration branch exactly; git diff --check passed. Restorations and this log addition remain unstaged; no commit or push.

## 2026-10-21 — Restore IML changes and resolve integration merge

- Merged integration commit 71649a9 locally with --no-commit. Resolved the sole conflict in test_schema_examples.py by preserving both integration image-classification cases and feature v3 baseline cases.
- Restored the three API entity/content-item files byte-for-byte from before removal commit 867f8e1, following clarification that these edits were made by IML colleagues. Integration's other API changes are preserved.
- Verification: 82 legacy and 265 Impresso 2 tests passed; the three restored API schemas also passed schema validation and exact-source comparison. No unresolved conflicts; staged diff whitespace check passed.
- HTTPS fetch used because SSH authentication was unavailable. Merge and resolutions are staged for review, with no commit or push. Earlier notes deferring these API changes are superseded by this decision.

## 2026-10-21 — Resolve remote feature-branch merge

- Resolved the example-registration ordering conflict between the local and remote feature branches. Kept the three image-classification cases before the v3 baseline cases, with every registration present exactly once.
- Verification: 82 legacy and 265 Impresso 2 tests passed. No commit or push; merge resolution staged for user completion.

## 2026-10-15

### Annotation API schemas (branch `feat/annotation-api-schemas`)

- Added `json/impresso-2/annotation-api/` with a README and 15 schemas for the 8 endpoints of
  `impresso-annotation.epfl.ch`, grouped in `entities/`, `embeddings/` and `image-classification/`.
  Names are hyphenated (`ner-request.v1`) so jsonschema2md gives each one its own page.
- Reused `common/timestamp.v1`, `common/model-id.v1#/properties/model_id`, `common/probability.v1`
  (nullable via `anyOf`) and the batch `image-classification.v1` level predictions (JSON-pointer refs).
- Entity `type` is a plain string; `nel-response` accepts a list, a single entity or `{}`.
- Added three annotation-api cases to `tests/test_schema_invalid.py`, the `Annotation API` group to
  `scripts/build_docs_site.sh`, and entries in `README.md` and `AGENTS.md`.
- `make tests` passed (227). `make format-check` reports 28 files that already failed before this
  change; none are in `annotation-api/`. `make documentation-imp2` passed; all existing top-level doc
  pages keep their names. IML's type generator (json-schema-to-typescript 16.0.0) renders all 15 schemas.
- Remaining: add examples from the real old-prod and dev fixtures (not yet in
  `impresso-serve/tests/data/contract/`) with their `IMPRESSO_2_CASES` entries, and set each `required`
  list to the keys present on both old prod and dev. The current lists are provisional and minimal.

## 2026-10-16

### Annotation API schemas: required keys, examples (branch `feat/annotation-api-schemas`)

- The schemas now describe impresso-serve (dev), not old prod; no fixtures are used. Each response
  schema's `required` is every field its pydantic `response_model` declares in
  `impresso-serve/src/impresso_serve/schema.py`: FastAPI sends them all, null-filled (checked with
  FastAPI 0.138.2 / pydantic 2.13.4). Request schemas are unchanged.
- `nel-response.nes` empty branch: `additionalProperties: false` plus `maxProperties: 0`
  (`maxProperties` alone would render as an index signature in IML's TypeScript).
- `wkd_pred` stays optional: it is sent on every linked entity but is not a declared model field.
- Added 23 hand-written examples under `examples/impresso-2/annotation-api/` and appended them to the
  end of `IMPRESSO_2_CASES`. Invalid cases: "NER seconds" missing, text embedding without `seconds`,
  image embedding without `ci_id`.
- `make tests` passed (252 Impresso 2, 82 legacy). Prettier is clean on the new files; `make format-check`
  still reports only the 28 pre-existing files. `make documentation-imp2` passed. IML's generator
  renders required keys as non-optional and nullable ones as `T | null`. Responses serialized through
  impresso-serve's own models validate.
- Caveat: `confidence_ner_type` uses the 0–1 probability ref; the NER code computes it as a ratio that
  is at most 1 in theory, but a label/P(O) desync could exceed 1.

## 2026-10-29 — Schema release procedure issue draft

- Prepared a GitHub issue covering independent immutable contracts, develop/master promotion, tagged collection releases, canonical HTTPS publication, manifests, and offline Python/Node consumption.
- Issue creation failed: GitHub connector returned HTTP 403 (resource not accessible by integration); local GitHub CLI reports an invalid token. No issue was created.
- Saved the complete issue draft at /tmp/impresso-schema-release-issue.md for submission after authentication is restored. No schema or packaging changes; tests not applicable.


## 2026-12-23 — External resources in the public Wikidata schemas (branch `codex/wikidata-external-resources`)

- Added optional `hdsId` and `wikipedia` to `WikidataItem`, `WikidataLocation` and `WikidataPerson`.
  Requested in review of impresso-middle-layer#818. The article object is inlined, because a shared
  `$ref` makes the middle layer's type generator emit clashing interface names.
- Both fields are optional, so existing responses stay valid.
- Legacy and Impresso 2 tests pass, and Prettier is clean on the changed files. The public API schemas
  have no entries in `tests/test_schema_examples.py`; valid and invalid samples were checked by hand.
- Remaining: once this is merged into `dev`, point the middle layer's submodule at the merged commit.

## 2026-12-23 — Name of the `not_image` class (branch `codex/non-image-region`)

- Renamed the title of `not_image` in `image-typology-v2-class.l0.v1` from "Not an image" to
  "Non-image region" and updated its description, as proposed in impresso-frontend#2045. The value
  `not_image` is unchanged, so existing data stays valid.
- Legacy and Impresso 2 tests pass, and Prettier is clean on the changed schema.
- Remaining: point the middle layer's submodule at the merged commit. Its generated type `NotAnImage`
  becomes `NonImageRegion`.

## 2026-12-31 — Names of the image classes (branch `codex/image-category-names`)

- Changed titles in `image-typology-v2-class.l0`, `l1` and `l3` to names that can be read on their own,
  as agreed in impresso-frontend#2262, for example "Scene with people" for `human_rep_scene`. The values
  are unchanged, so existing data stays valid.
- Added the optional `imageTypeValues` to the public `Image` entity: the stored values behind the labels
  in `imageTypes`. Existing responses stay valid.
- Remaining: point the middle layer's submodule at the merged commit, regenerate its types and let it read
  the titles of all four levels.
