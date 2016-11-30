## Fields

All datasets should have the following set of fields:

- `beneficiary_name` (string, raw)
- `funding_period_number` (string, codelist)
- `fund_name` (string, codelist)
- `cci_program_code` (string, codelist)
- `project_name` (string, raw)
- `total_amount` (number, cleaned*) 
- `year` (date, cleaned*)
- `starting_date` (date, cleaned*)
- `beneficiary_country_code` (string, codelist)
- `beneficiary_nuts_code` (string, codelist)

(*) cleaned = parsed, casted and verified

## Back-end

The above data should be available on [Open-Spending](http://next.openspending.org) as:

1. Individual datasets (`.csv` data and `.json` datapackage)
2. Unified dataset (`.csv` data and `.json` datapackage)

## Front-end

The [website](http://www.subsidystories.eu/) should embed Open-Spending iframes.
