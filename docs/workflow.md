# Data workflow

1. **Ingest**: preserve raw files and record source, date and license.
2. **Normalize**: standardize taxon names, coordinates, dates and units.
3. **Validate**: check required IDs, coordinate ranges, impossible depths, duplicate keys and denominator consistency.
4. **Link**: join community, trait, environment and carbon tables only through explicit site/plot/taxon keys.
5. **Audit**: produce missingness, coverage, duplicate and unmatched-record reports.
6. **Analyze**: calculate community metrics and trait–environment–carbon relationships with documented assumptions.
7. **Export**: publish clean tables, scripts, figures and a machine-readable provenance log.

All transformations should be deterministic and rerunnable.