# CDS Atlas — S/4HANA tables and CDS views

Download the repository ZIP, extract it, and open `index.html` in a browser. The dashboard, JavaScript, styles and catalog are bundled in one offline file. No server or SAP credentials are required.

Search by table name, description or CDS view. Try MARA or VBAK. Select **All views** on a result to browse related candidates. Filter by module, bookmark views, or export all matches as CSV. The catalog guide provides a CSV template for importing your own mappings. Imports and bookmarks stay in the browser.

## Coverage and limitations

The S/4HANA 2025 FPS01 reference snapshot covers 20,018 tables, 116,836 distinct CDS names and 272,122 candidate relationships. Three tables have no candidate. The snapshot does not cover every installed release or custom object. Validate field semantics, authorizations and release status in your own SAP system.

Module groups are approximate. Summaries use curated descriptions or mapped-field counts and examples where official labels are unavailable.

## Sources and attribution

- [SAP Project Kernseife CDS Mapper](https://github.com/SAP/project-kernseife/tree/main/tools/cds-mapper) — table and candidate records reduced to names, coverage details, selected field examples and status flags.
- [SAP Cloudification Repository](https://github.com/SAP/abap-atc-cr-cv-s4hc) — application components used alongside naming conventions and business terms to estimate module groups.

Source metadata copyright SAP SE or an SAP affiliate company and contributors. The Apache 2.0 license text for the source material is embedded in the dashboard under Catalog guide.
