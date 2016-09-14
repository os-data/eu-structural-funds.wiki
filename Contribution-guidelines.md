# Contribution guidelines

WARNING: These guidelines are outdated. For sourcing guidelines, go to the [sourcing page](https://github.com/os-data/eu-structural-funds/wiki/Sourcing-guidelines)

This page is a step by step guide through the processing pipeline, building on Bela's work so far and the workshop held on July 1 2016... I hope it will simplify the onboarding process for contributors. Following common guidelines will also make it easier for people (and scripts) to pick up where others have left off. 

## 1. Source the dataset

By law, publicly released data should include the following fields: 

![Fields](https://github.com/os-data/eu-structural-funds/blob/master/resources/images/fields.official.png "Required fields")

That's probably not the case so we have looser constraints. Check your dataset against [fields.official.yaml ](https://github.com/os-data/eu-structural-funds/blob/master/fields.official.yaml). If some of the `required` fields are missing, please raise an issue and consider [filing an FOAI](https://www.asktheeu.org).

## 2. Create a folder

Start by creating a source folder for your dataset using [ISO-3166-1](https://en.wikipedia.org/wiki/ISO_3166-1) country codes (say `data/hr/` for Croatia). If you have regional datasets, create subfolders using the *NUTS* nomenclature found on [Eurostat](http://ec.europa.eu/eurostat/portal/page/portal/nuts_nomenclature/introduction). For example:

```
data/
data/de/DE4         # Source folder for Brandenburg 
data/de/DE3         # Source folder for Berlin
```

You can find the correspondance between geocodes and human readable names in `geocodes.nuts.csv` (which you can view [directly in Github]()). 

## 3. Describe and extract the data

### Extract

If the dataset is easily accessible, download it. If not, scrape it. If you can't, document your findings in the `README.md` and file an issue. Someone else will do the scraping. Feel free to add any extra documents that might be useful in the folder. 

Once you've downloaded the data, please __avoid modifying__ the file. Don't rename it. Don't clean it. Don't change it's format. Just dump it as you found it. 

### Describe

Whether you've managed to download your dataset or not, __describe__ your raw data using the [datapackage](http://specs.frictionlessdata.io/data-packages/) specification. It's the simplest [Frictionless-Data]() format in store. You can copy the `datapackage.template.raw.json` file into the source folder, modify it, and then [validate it online](https://github.com/okfn/datapackage-validate). Or you can use the [data packager webinterface](http://datapackagist.okfnlabs.org/), but please include all the fields defined in the template.

Last, __name__ your datapackage by year. So if your dataset covers 2013 and 2014, your filename will be called `2013.2014.raw.json`. Okay, so by now, you've probably got a folder that looks like this:

```
README.md                      
original_raw_data_filename.xlsx      # If you managed to download the data  
more_useful_information.pdf          # Optional
2013.2014.raw.json                   # Points to .xlsx but could point online
```

## 4. Transform the data

A great tool for data wrangling seems to be [Open-Refine](http://openrefine.org/) but Excel might suffice in some cases. Please try to document the crazy things your did to your data in the `README.md`, especially if it's crazy. Leaving breadcrumbs of intermediate steps also improves tracability. If you do so, it would be nice to stick to `csv` and use the following convention:

```
original_raw_data_filename.1.csv
original_raw_data_filename.2.csv
original_raw_data_filename.3.csv
```

__Categories__: Part of the clean-up process is to identify columns that contain categories common across all datasets. The list of these columns is in `codelist.yaml`. There's probably translation involved and maybe even reconciliation (the same category spellt in different ways).

## 5. Make a fiscal datapackage

__You're done!__ In the previous step, you brought your dataset in compliance with the [fiscal datapackage specifications](http://fiscal.dataprotocols.org/). That was the whole point. Your dataset columns should now match the schema defined in `datapackage.template.fiscal.json`. And since the meta-information is the same as for the raw datapackage, a robot can come along, generate a fiscal datapackage called `2013.2014.fiscal.json`, verifiy that all is okay and upload everthing into [Open-Spending](http://next.openspending.org) for you... something like that...



----

This is a work in progress. I suggest we try it and wiki what doesn't feel right. 

*Loic*