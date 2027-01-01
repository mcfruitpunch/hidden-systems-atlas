# Coverage Audit — Baseline 1

**Audit date:** 2026-12-31  
**Scope:** Initial research-ecosystem directory and cultural/educational archive.  
**Status:** Desk audit; recommendations are discovery leads, not completed editorial verification.

## Executive finding

The founding catalogue is a useful global discovery scaffold, but it is not yet a balanced atlas. Its 25 organizational records lean toward international infrastructure, U.S.-based accountability resources, and general human-rights institutions. Its 30 cultural records are predominantly English-language film and books, with relatively little regional journalism, oral history, survivor-led work, audio, or primary-source collections.

This is a coverage diagnosis, not a quality judgment about the listed organizations or works. Absence from the catalogue does not imply absence of work in a region or field.

## 1. Baseline catalogue profile

### Research ecosystem (25 records)

The current directory has strong starting coverage in:
- Cross-border financial and organized-crime research (OCCRP Aleph, ICIJ, GI-TOC).
- U.S. political money, public records, and whistleblower support (OpenSecrets, MuckRock, GAP, Whistleblower Aid).
- Open-source and digital evidence methods (Bellingcat, WITNESS, Amnesty Citizen Evidence Lab, Forensic Architecture).
- International human-rights and press-freedom institutions (HRW, FIDH, CPJ, Freedom of the Press Foundation).
- Missing persons and migration-related documentation (ICRC, IOM Missing Migrants, NCMEC).

The main weakness is not the absence of international organizations; it is the shortage of locally rooted organizations, specialist archives, and regional networks represented as first-class records.

### Cultural archive (30 records)

The archive currently has a strong film/book backbone and useful distinctions between documentary, dramatization, fiction, satire, and political argument. It is nevertheless narrow in:
- Geographic origin and language.
- Audio journalism, podcasts, radio, oral history, and testimony.
- Survivor-led and community-led work.
- Labor, colonial extraction, land dispossession, environmental crime, and public-health case histories.
- Practical learning materials, source-document collections, and methodological works.

## 2. Coverage gaps and priority

| Priority | Gap | Why it matters | Recommended response |
|---|---|---|---|
| P0 | Regional newsroom representation | Global networks rely on local reporting, language, context, and source relationships. | Add a balanced first tranche of locally rooted outlets and regional networks. |
| P0 | Survivor-centered and missing-persons ecosystem | Existing entries are mainly large institutions; specialist and survivor-led support is not mapped. | Map survivor-led organizations, family associations, forensic identification and documentation bodies; publish only safe public-facing information. |
| P0 | Labor exploitation and supply chains | Forced labor appears in the media archive but the institutional directory lacks a dedicated labor-rights research spine. | Add ILO resources, worker-led groups, labor-rights monitors, and supply-chain investigation networks. |
| P1 | Environmental and resource crime | Global Witness is present, but environmental investigative journalism and specialist datasets are underrepresented. | Add Oxpeckers, Environmental Reporting Collective, Mekong Eye, and relevant public datasets. |
| P1 | Colonialism, land, Indigenous sovereignty | Major historical and contemporary systems are not adequately represented. | Add Indigenous-led media, land-rights archives, decolonial scholarship, and community-controlled documentation protocols. |
| P1 | State violence, prisons, policing, and detention | The archive includes selected films but few specialist monitoring, legal, and documentation resources. | Map credible monitoring bodies, court archives, commissions, and local organizations by jurisdiction. |
| P1 | Regional and language diversity | English-language global hubs can obscure local reporting and uneven access. | Add language, country/territory, and locally based reporting fields; preserve original-language names and links. |
| P2 | Corporate ownership, procurement, lobbying, and public contracts | Current entries cover some political money and influence mapping but not the full institutional lifecycle of public/private power. | Add beneficial ownership, procurement, sanctions, company registries, court records, and public-contract databases by jurisdiction. |
| P2 | Information operations and platform governance | Surveillance and data privacy appear in the archive, but disinformation research and platform accountability are thin. | Add transparent research institutions and methodological resources; distinguish coordinated behavior from ordinary political speech. |
| P2 | Cultural formats beyond film/books | Music is represented, but radio, podcasts, oral histories, archives, visual journalism, and local-language works are scarce. | Expand formats and geographic diversity before simply increasing the number of titles. |

## 3. High-value candidate additions

These are candidates for verification and inclusion, not endorsements. Confirm current operations, editorial independence, scope, access, and licensing before marking reviewed.

### Regional investigative reporting and networks

| Candidate | Region / focus | Why it fills a gap | Discovery source |
|---|---|---|---|
| African Network of Centers for Investigative Reporting (ANCIR) | Africa; cross-border investigations and data journalism | Adds a Pan-African network and locally rooted newsroom collaboration. | https://investigate.africa/ |
| Oxpeckers | Africa; environmental investigative journalism | Adds specialist reporting on environmental crime and resource extraction. | https://oxpeckers.org/ |
| CENOZO | West Africa; investigative reporting and journalist support | Adds regional training, mentoring, and legal-support capacity. | https://www.cenozo.org/ |
| Quinto Elemento Lab | Mexico; investigative journalism | Adds a locally rooted Latin American newsroom and collaborative reporting model. | https://quintoelab.org/ |
| OjoPúblico | Peru; data-driven investigations, human rights, environment | Adds Latin American investigative reporting and data methods. | https://ojo-publico.com/ |
| CLIP | Latin America; cross-border investigations | Adds a regional collaborative investigative organization. | https://www.elclip.org/ |
| Arab Reporters for Investigative Journalism (ARIJ) | Middle East / North Africa; training and collaboration | Adds a major regional investigative journalism network. | https://arij.net/ |
| Daraj | Middle East; independent reporting and investigations | Adds locally rooted reporting and underrepresented regional perspectives. | https://daraj.media/ |
| Philippine Center for Investigative Journalism (PCIJ) | Philippines; investigative reporting | Adds a long-standing Southeast Asian investigative newsroom. | https://pcij.org/ |
| HaRDstories | Southeast Asia; human rights, labor, land, environment | Adds locally based reporting on overlooked community and environmental issues. | https://hardstories.org/ |
| Environmental Reporting Collective | Multi-region; cross-border environmental investigations | Adds a specialist collaborative network connecting local reporting across borders. | https://investigative.earth/ |
| Mekong Eye | Mekong region; environment and development | Adds region-specific environmental and development reporting. | https://www.mekongeye.com/ |
| In-depth Solomons | Solomon Islands / Pacific; independent investigative reporting | Adds a Pacific newsroom perspective currently missing from the directory. | https://indepthsolomons.com.sb/ |

### Specialist research and protection infrastructure

Investigate additions in these categories before adding more general-purpose organizations:
- International Labour Organization (ILO) research and labor standards; pair global materials with worker-led and country-level organizations.
- Worker Rights Consortium and Electronics Watch for supply-chain and workplace monitoring, with clear notes on scope and methodology.
- Environmental Reporting Collective and UNESCO's reporting-environment resource directory as discovery gateways, not substitutes for source review.
- International Commission on Missing Persons (ICMP) for forensic identification and missing-persons expertise; distinguish its mandate from humanitarian family tracing.
- National and regional legal-aid, journalist-safety, and survivor-support groups, selected through transparent criteria and without publishing sensitive contact or case information.
- Indigenous-led media and documentation organizations identified through regional partners; do not treat Indigenous communities as a single category or extract knowledge without consent.

## 4. Structural improvements to the data model

The current CSV fields are too limited to measure coverage or make safe comparisons. Add fields in a controlled schema revision:

- `countries_or_territories`: semicolon-separated ISO 3166-1 alpha-2 codes where applicable; allow documented exceptions for disputed or non-sovereign territories.
- `regions`: controlled vocabulary (e.g. West Africa, Southeast Asia, Pacific Islands).
- `languages`: languages used for original reporting and/or services; do not infer from location.
- `organization_type`: newsroom, network, archive, dataset, watchdog, service_provider, research_institute, union, community_organization.
- `topics`: controlled multi-value vocabulary rather than one broad focus.
- `methods`: e.g. document_analysis, data_journalism, field_reporting, geospatial_analysis, forensic_identification, oral_history.
- `audiences_and_users`: who the resource serves (journalists, families, researchers, affected communities, public).
- `access_model`: open, registration, restricted, paid, case-by-case, unknown.
- `license_or_reuse_terms`: exact terms or `not_stated`; never assume open access means open reuse.
- `last_verified`, `verification_source`, `reviewer`, `review_status`.
- `limitations_and_risks`: jurisdictional, sampling, safety, language, bias, and known data gaps.

For media records, add original_language, country_or_region_of_origin, primary_source_links, bibliography, content_notes, accessibility, and availability_checked_on.

Do not add a numerical “trust score.” Evaluate specific claims and methods, not the reputation of an entire institution as a proxy for truth.

## 5. Editorial rules for the next expansion

1. Build a balanced candidate queue by region and topic before adding records.
2. Prefer local and regional organizations where they provide original reporting or direct community knowledge.
3. Use global directories (GIJN, OCCRP, UNESCO) as discovery maps, then verify candidates on their own websites and independent sources.
4. Distinguish a newsroom, advocacy organization, service provider, dataset, and archive. They serve different purposes and have different incentives.
5. Record funding, governance, corrections policy, methodology, and known limitations when publicly available.
6. Do not publish private survivor details, sensitive contact channels, unredacted documents, or unverified allegations.
7. Keep a record's inclusion separate from endorsement. Link to methodology and explain what a database does not establish.
8. Review regional balance periodically; do not equate number of entries with quality of coverage.

## 6. Suggested next implementation sequence

### First tranche (highest leverage)
- Add 10–15 verified regional reporting organizations across Africa, Latin America, MENA, South Asia, Southeast Asia, and the Pacific.
- Add 5–8 specialist resources covering labor, environmental crime, missing-person identification, and journalist/survivor protection.
- Add explicit language and geographic coverage fields.
- Add a “how to use this resource safely” note for sensitive datasets and survivor-facing services.

### Second tranche
- Build topic-specific resource maps for labor exploitation, environmental/resource crime, state violence, and political finance.
- Expand the cultural archive with regional journalism, podcasts, oral histories, books, and primary-source collections.
- Add bibliographies and source links to every media entry before treating it as reviewed.

## 7. Sources consulted for this desk audit

- GIJN global member directory: https://gijn.org/membership/gijn-global-network/
- GIJN investigative journalism organizations resource: https://gijn.org/resource/investigative-journalism-organizations/
- OCCRP global network: https://www.occrp.org/en/feature/our-global-network
- ICIJ about and network: https://www.icij.org/about/
- UNESCO, Reporting the Environment resources: https://www.unesco.org/en/reporting-environment-resources-journalists
- ANCIR: https://investigate.africa/
- HaRDstories: https://hardstories.org/about-us
- Philippine Center for Investigative Journalism resource hub: https://pcij.org/jac-resource-hub/
- Environmental Reporting Collective: https://investigative.earth/about/
- IFJ Asia-Pacific: https://www.ifj.org/regions/asia-pacific

## Limitations

This is a desk-based baseline audit of the current seed files, not a complete census of global investigative organizations. Search visibility, language, internet access, censorship, funding instability, and organizational survival all affect discoverability. Candidate organizations have not yet undergone full due diligence. Treat the recommendations as a research queue, not a final ranking.
