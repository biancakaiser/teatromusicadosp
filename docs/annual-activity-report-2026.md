# Teatro Musicado SP — Annual Activity Report (2026)

**Reporting basis:** completed items marked `closed` in the project backlog available for this report, principally issues #9–68.  
**Period represented:** March–September 2026, based on the creation and closure dates recorded on those issues. This is a backlog-based report, not an independent technical audit. The board’s full iteration schedule and milestone due dates were not available in the retrieved records; dates below therefore reflect issue activity rather than promised deadlines.

## Executive summary

The year’s completed work moved Teatro Musicado SP from technical discovery and a WordPress/Tainacan proof of concept toward a structured, maintainable digital collection. The work established the target data model, migrated and related collection records, improved discovery and presentation, and documented operational and user-support needs. A parallel maintenance stream addressed the Espresso application’s search defect and infrastructure costs. Later work explored a more capable public Espetáculos dashboard, culminating in a normalized data and synchronization approach.

The master schedule below is reconstructed from dated closed backlog items. It is a sequence of workstreams, not a claim that every issue in a milestone was completed in that exact order.

## Master schedule and key milestones

| Period (2026) | Milestone / workstream | Intended outcome and key completion points |
|---|---|---|
| March–July | **WordPress: Redesign e Aplicabilidade** (milestone #6) | Establish a viable visual and interaction direction for the WordPress/Tainacan experience. Completed the theme proof of concept (#11), style guide (#13), and visual identity concept (#18); the concept was closed in July. |
| March–September | **WordPress: Estruturação Tainacan** (milestone #2) | Model the archive’s principal entities and relationships, improve collection records, and make the Tainacan experience usable for research and cataloguing. Work began with data-model and migration proofs of concept (#9–10), and continued through relationship modeling, content structure, filtering, and user-facing display. Major linked work completed through September includes #17, #20–24, #26, #29–37, #43–45, #54, #56, and #58. |
| April–August | **Espresso: Atualizações e Manutenções** (milestone #3) | Keep the legacy Espresso service reliable while resolving search and infrastructure issues. The date-filter defect was closed (#16); AWS cost investigation and a lower-cost hosting migration were completed in August (#46, #49); a multiple-translator/adaptor data issue was resolved (#57). |
| July–September | **WordPress: Migração e Sustentação** (milestone #4) | Make migration, identifiers, hosting, quality assurance, and ongoing administration sustainable. Completed work covered final validation and interoperability (#12), HTML-safe export and relationship mapping (#33, #36), stable IDs and URL slugs (#47–50), server requirements (#51), and practical user documentation (#55, #60). |
| July–September | **WordPress: Novo dashboard de Espetáculos** (milestone #5) | Define and build a public, searchable presentation of Espetáculos, with efficient grouping, filtering, and reliable data updates. Technical evaluation and a data-access spike (#52, #62) informed the dashboard parent activity (#63) and its normalized-table, aggregation, filtering, synchronization, and refresh tasks (#64–68). Completed listing and sorting work included #39–40 and #53. |

### Milestone objectives and outcomes

**1. WordPress: Redesign e Aplicabilidade (#6).** Objective: test how the project’s identity and core navigation could translate to WordPress/Tainacan while leaving room for future redesign. The closed work delivered a theme POC, a style guide, and a visual identity concept (#11, #13, #18). Together these reduced design and implementation uncertainty before broader platform work.

**2. WordPress: Estruturação Tainacan (#2).** Objective: represent the archive’s people, companies, plays, theatres, functions, performances, and related records in a coherent Tainacan structure, then make those relationships intelligible to users. Completed activities included tool selection and training (#17, #20); data-model and migration POCs (#9–10); relationship/import investigation and setup (#21, #31–32); cataloguing and relationship records (#34); restructuring entity fichas (#22–26, #35); automatic links and role filtering (#23, #37, #43–44, #58); layout and label improvements (#45, #54, #56); and backlog planning (#29). Issue #30 documented a platform limitation in filtering related-collection metadata and redirected that need toward a dedicated Espetáculos solution.

**3. Espresso: Atualizações e Manutenções (#3).** Objective: preserve the operation of the existing Espresso service while reducing defects and unnecessary infrastructure cost. Completed work fixed date-based search (#16), audited unexpected AWS charges (#46), planned and carried out a lower-cost hosting migration (#49), and corrected the ability to associate multiple translators/adaptors with a production (#57).

**4. WordPress: Migração e Sustentação (#4).** Objective: support a dependable migration and long-term administration through data portability, traceable identifiers, operational readiness, and documented procedures. The completed backlog includes final CRUD/interoperability validation (#12); HTML-preserving exports and relationship mapping (#33, #36); collection IDs, automatic sequential IDs, and ID-based slugs (#47–50); server provisioning requirements (#51); and Tainacan use/cataloguing guides (#55, #60). These activities aimed to protect historical references and data relationships while lowering the support burden for future administrators.

**5. WordPress: Novo dashboard de Espetáculos (#5).** Objective: provide a public way to explore Espetáculos that is not constrained by native related-metadata filtering, and keep the result accurate as collection data changes. The team completed technical assessment and a hooks-based feasibility spike (#52, #62), the parent activity for a public listing foundation (#63), a normalized data table (#65), grouping and totals (#66), filters (#67), and Tainacan synchronization and automatic refresh (#64, #68). Completed companion work delivered grouping by company (#39–40) and interactive spreadsheet filters/sorting (#53). The approach prioritizes efficient queries and dependable updates rather than relying solely on the existing collection view.

## Completed epic-level activities

The backlog records the following initiative-sized activities, whose objectives connect the milestones above:

- **Platform and migration proofs of concept (#9–10, #11):** validate the mapping of the legacy relational model and its data into Tainacan, preserve relationships and media, and test a compatible WordPress presentation layer.
- **Collection structure and researcher experience (#22–26, #34–37, #43–45, #54, #56, #58):** improve metadata and record layouts, connect people with companies and creative work, expose relevant roles, and make related information easier to navigate.
- **Migration and operational readiness (#12, #33, #36, #47–51, #55, #60):** provide stable identifiers and URLs, portable exports, relationship mapping, hosting requirements, validation, and user guidance.
- **Espetáculos dashboard (#52, #62–68):** establish the technical direction and implement the data foundation, filters, grouping, and synchronization needed for a usable public listing.
- **Espresso reliability and cost control (#16, #46, #49, #57):** restore date search, investigate costs, reduce hosting expense, and fix a production-recording limitation.
- **Design direction (#11, #13, #18):** define and test the project’s visual language and its application in WordPress.

## Overall result and reporting note

By the end of the recorded period, the backlog shows a substantial transition from discovery to delivery: a structured Tainacan archive and its relationships were established; migration and administration practices were documented; the legacy application received reliability and cost-focused maintenance; and the Espetáculos dashboard gained a defined architecture and core data capabilities. The schedule also records the evolution of scope where platform limitations required a dedicated solution.

**Status caveat:** “Completed” here means the issue was marked closed in GitHub. Some issue bodies retain unchecked acceptance criteria, and closure dates occasionally appear as relative values in the retrieved data. Accordingly, this report summarizes closed backlog activities and their stated objectives; it does not assert that every acceptance criterion was independently verified or that the board’s planned dates were met.
