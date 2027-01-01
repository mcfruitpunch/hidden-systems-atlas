# Foundational Record Schema

Schema version: 2.0

The CSV directories are discovery indexes. They do not replace a complete record with source-level citations and review notes. Unknown values must be recorded as `not_verified`, `not_stated`, or `not_checked`, not guessed.

## Research ecosystem entry

Required identity and classification:
- `id`: stable lowercase slug.
- `name`: official or commonly used name.
- `website`: canonical public URL.
- `organization_type`: controlled type such as newsroom, network, archive, dataset, watchdog, service_provider, research_institute, union, community_organization, intergovernmental_specialist_body.
- `focus_areas`: controlled multi-value list; avoid a single catch-all label.

Coverage:
- `countries_or_territories`: ISO 3166-1 alpha-2 codes where applicable; use `not_verified` until confirmed. Do not force disputed or non-sovereign territories into a misleading code.
- `regions`: controlled regional vocabulary, with specific subregions where possible.
- `languages`: languages actually used in reporting, service delivery, or resources; distinguish interface languages from publication languages.

Methods and audience:
- `methods`: e.g. document_analysis, data_journalism, field_reporting, geospatial_analysis, forensic_identification, oral_history, worker_interviews, statistical_estimation.
- `audiences_and_users`: e.g. journalists, families, researchers, workers, unions, public authorities, public.
- `methodology_url`: direct methodology/about page where available.

Access, reuse, and verification:
- `access_model`: public, registration, restricted, paid, case_by_case, mixed, not_checked.
- `license_or_reuse_terms`: exact license/terms or `not_stated`; never infer reuse permission from free access.
- `api_or_download`: verified API/download details or `unknown`.
- `last_verified`: ISO date of the last human check.
- `verification_source`: URL supporting the specific directory description.
- `review_status`: proposed, seed_needs_editorial_review, reviewed, needs_correction, archived.
- `limitations_and_risks`: sampling, jurisdiction, safety, language, access, bias, and known data gaps.

Suggested YAML shape:
```yaml
id: org-example
name: Example organization
website: https://example.org/
organization_type: newsroom
focus_areas: [investigative_journalism]
countries_or_territories: [XX]
regions: [West Africa]
languages: [not_verified]
methods: [document_analysis, field_reporting]
audiences_and_users: [journalists, public]
methodology_url: https://example.org/methodology
access_model: public
license_or_reuse_terms: not_stated
api_or_download: unknown
coverage_notes: "Describe what is covered and excluded."
limitations_and_risks: ["Describe material limits and safety considerations."]
last_verified: YYYY-MM-DD
verification_source: https://example.org/about
review_status: proposed
```

## Cultural archive entry

In addition to identity, creator, year, format, and classification, record:
- `original_language`
- `country_or_region_of_origin`
- `topics`
- `primary_source_links`
- `bibliographic_sources`
- `content_notes`
- `accessibility`
- `availability.status` and `availability.checked_on`
- `license_or_reuse_terms`
- `review_status`

Keep fiction, dramatization, documentary, testimony, journalism, and primary records distinct. A documentary is not automatically a primary source for every claim it makes.

## Evidence and safety principles

- Do not create a numerical trust score for an organization or person.
- Evaluate claims, records, and methods individually.
- An entity's inclusion, association, or appearance in a dataset is not proof of wrongdoing.
- Never publish protected personal data, sensitive survivor information, or unredacted records.
- AI-generated classifications and summaries remain suggestions until human review.
