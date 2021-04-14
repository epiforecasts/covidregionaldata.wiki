# Adding a new data set to `covidregionaldata`

Thank you for contributing to covidregionaldata! Please make sure you have read our contributing guide before reading on (see it [here](https://github.com/epiforecasts/covidregionaldata/tree/master/.github/CONTRIBUTING.md)).

## Adding a prototype function

Our datasets are implemented using R6 methods. You can read more about these methods [here](https://adv-r.hadley.nz/r6.html/).

This document will not describe in detail the mechanics of the top-level `DataClass` class, but 
the main (and sometimes only) thing you need to do to add a new data source to `covidregionaldata`
is to create a new class which inherits from `DataClass` and "fills out" the framework it provides.
Lots of the hard work of downloading, processing and returning is done by functions in the `DataClass`
ancestor or in some additional functions in `utils.R`.

With this basis, there are two approaches to making a new class. The first is to work from 
the `CountryTemplate.R` class. The second is to model your class on an existing one.

## A (mostly) blank slate: working from the template

To help get you started we have provided a template [here](https://github.com/epiforecasts/covidregionaldata/blob/master/inst/CountryTemplate.R). As a first step copy this template into the `R` folder of your local copy of `covidregionaldata` and rename it to the country or data source you are adding support for. You should also rename all the `CountryTemplate` uses in the template (either using camel case if in code or using title case if written as text). For the next steps see [here](https://github.com/epiforecasts/covidregionaldata/blob/master/R/France.R) for an example simple dataset class and [here](https://github.com/epiforecasts/covidregionaldata/blob/master/R/UK.R) for a complex class. 

## Imitation is sincere flattery: copying from an existing model

`covidregionaldata` already provides data from several different sources
and classes have been written to function
with a variety of input. Someone has probably already done something similar to what you need to
do, and in this case you can see what steps have been put into each method, and which methods have been left out.

This approach will let you start with a framework with the parts you need already and you'll be able to see what other classes have done in each function to get an idea of what you need to do for yours.

### Simple flow diagram for choosing a model to work from

* Q1: Do you have data only for level 1?
  - Yes
    -  Model based on Cuba or Canada or SouthAfrica or Italy or India [or ...]
  - No
    - Q2: Is your data available as separate sources for levels 1 and 2?
      - Model on USA, look at France
    - Q3: Is your data available is only for level 2 but then aggregated to get level 1 data?
      - Model on Lithuania or Brazil or Germany
    -  Q4: Is some data available only at certain levels?
       - Model on Belgium (see also France)
    - Q5: Are you doing something different from all the others?
      - Look at UK, but this probably isn't what you want to do. 


## Source data

You need an open and accessible data source, preferably in the form of 
a CSV file updated on a regular basis and accessible for download with a
fixed (or predictable) URL.

## Output data

Below is a list of the columns which `get_regional_data` will return
for each country. You probably won't have data for all these columns
and you do _not_ need to generate empty or `NA` columns. Gaps in your data 
will be filled with `NA`, and cumulative sums will be calculated where
necessary.

At a minimum, your `get_regional_data_*` function should provide `date`,
one of `region_level_1` or `region_level_2` (as appropriate),
one of `level_1_region_code` or `level_2_region_code` (as appropriate),
and one of `cases_new`, `cases_total`, `deaths_new`, `deaths_total`,
`recovered_new`, `recovered_total`, `tested_new`, `tested_total`.

`date`
:  the date that the counts were reported (YYYY-MM-DD).

`region_level_1`
:  the level 1 region name. This column will be named differently
for different countries (e.g. state, province),
but this renaming is done by the function which calls 
your `get_regional_data_*` function, based on what is present in 
`get_info_covidregionaldata` (see below)

`level_1_region_code`
:  a standard code for the level 1 region. The column name 
reflects the specific administrative code used. Typically
data returns the
[ISO 3166-2 standard](https://en.wikipedia.org/wiki/ISO_3166-2),
although where not available the column will be named differently 
to reflect its source.

`region_level_2`
:  the level 2 region name. This column will be named differently
for different countries (e.g. city, county).
This renaming is done by `DataClass` functions based on what is
stored 

`level_2_region_code`
:  a standard code for the level 2 region. The column will be named
differently for different countries (e.g. `fips` in the USA).

`cases_new`
:  new reported cases for that day

`cases_total`
:  total reported cases up to and including that day

`deaths_new`
:  new reported deaths for that day

`deaths_total`
:  total reported deaths up to and including that day

`recovered_new`
:  new reported recoveries for that day

`recovered_total`
:  total reported recoveries up to and including that day

`hosp_new`
:  new reported hospitalisations for that day

`hosp_total`
:  total reported hospitalisations up to and including that day
(note this is cumulative total of new reported, _not_ total 
currently in hospital)

`tested_new`
:  tests for that day

`tested_total`
:  total tests completed up to and including that day

## How to download data

## How to clean data

lean your data. You should probably use `lubridate::as_date`
(or another function) to generate the `date` field.

You may need to convert local region names, or adjust them. 

You may want to remove fields which have no use to the end user (e.g., 
codes used for regions which do not correspond to ISO:3166 standards or
the codes you will
return).

General practice is to only return the data fields which
`covidregionaldata` processes and provides, as listed above. If you don't
have all these fields, they will be calculated where possible or replaced
with `NA` where appropriate.

### How to clean data when there is only one level

### How to clean data with multiple levels

### Finding ISO 3166-2 codes

Ideally we use ISO 3166-2 codes for sub-national regions at levels 1 and 2.
Wikipedia provides a
[list of countries with the ISO 3166-2 codes
available](https://en.wikipedia.org/wiki/ISO_3166-2). 
The ISO provides
an [online browsing platform of country codes](https://www.iso.org/obp/ui/#home)
giving authoritative data, but the results mix levels 1 and 2
making it less straightforward for conversion and use.

The following code, adjusted from a version for France, was initially
used to create lookup tables of Lithuanian municipality and county
codes.

```{r example code to scrape ISO3166 codes, eval=TRUE, echo=TRUE}
level_2_codes_url <- "https://en.wikipedia.org/wiki/ISO_3166-2:LT"
level_2_codes_table <- level_2_codes_url %>%
 xml2::read_html() %>%
 rvest::html_nodes(xpath = '//*[@id=\"mw-content-text\"]/div/table') %>%
 rvest::html_table(fill = TRUE)

level_2_codes_table
```

## How to incrementally implement the prototype class

## How to test the prototype class

## Tips and general guidance

### Run `lintr`

`lintr` will pedantically check your code for style. Note that the default
line length for `covidregionaldata` is now set to 120, so you can ignore
some of the warnings about line lengths.

```{r}
lintr("R/CountryName.R")
```

### Run `styler`

`styler` will apply most of the fixes which you would have to do by
hand to make `lintr` happier with your code.

```{r}
styler::style_file("R/CountryName.R")
```

### User `prefixer` to clean non-ASCII source

Your data source or your region names may use non-ASCII characters. The
[prefixer::](https://github.com/dreamRs/prefixer) add-in has [a handy tool
for converting non-ASCII characters to
escaped versions](https://github.com/dreamRs/prefixer#not-ascii).

*This is a work in progress. Please comment in [this](https://github.com/epiforecasts/covidregionaldata/issues/268) issue if interested in expanding this guide.*

