# Foundational Record Schema

## Research ecosystem entry
```yaml
id: org-example
name: Example organization
record_type: research_organization
website: https://example.org/
focus_areas: [investigative_journalism]
geographic_scope: international
resources:
  - name: Public database
    url: https://example.org/database
    resource_type: database
    access: public
    license: unknown
methodology_url: null
api_or_download: unknown
coverage_notes: "Describe coverage and exclusions."
limitations: []
last_checked: YYYY-MM-DD
review_status: proposed
sources: [https://example.org/about]
```

## Cultural archive entry
```yaml
id: media-example
title: Example title
creator: Creator name
year: 2000
format: documentary_film
classification: documentary
historical_basis: "Real-world basis and dramatization."
topics: [institutional_accountability]
educational_value: "What a learner can understand."
limitations: []
content_notes: []
availability:
  status: not_checked
  checked_on: null
  links: []
bibliographic_sources: []
review_status: proposed
```

Use portable YAML/JSON-compatible fields. Suggested media formats: documentary_film, fiction_film, television_series, book, song, album, podcast, article, reportage, poetry, speech, oral_history, visual_art, theatre, other. Access values: public, subscription, library, purchase, restricted, not_checked, unavailable.
