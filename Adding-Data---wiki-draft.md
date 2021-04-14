# Adding a new data set to `covidregionaldata`

Thank you for contributing to covidregionaldata! Please make sure you have read our contributing guide before reading on (see it [here](https://github.com/epiforecasts/covidregionaldata/tree/master/.github/CONTRIBUTING.md)).

## Adding a prototype function

Our datasets are implemented using R6 methods. You can read more about these methods [here](https://adv-r.hadley.nz/r6.html/). To help get you started we have provided a template [here](https://github.com/epiforecasts/covidregionaldata/blob/master/inst/CountryTemplate.R). As a first step copy this template into the `R` folder of your local copy of `covidregionaldata` and rename it to the country or data source you are adding support for. You should also rename all the `CountryTemplate` uses in the template (either using camel case if in code or using title case if written as text). For the next steps see [here](https://github.com/epiforecasts/covidregionaldata/blob/master/R/France.R) for an example simple dataset class and [here](https://github.com/epiforecasts/covidregionaldata/blob/master/R/UK.R) for a complex class. 

## Choosing a model

* Q1: Do you have data only for level 1?
  - Yes
    -  Model based on Cuba or Canada or SouthAfrica or Italy or India [or ...]
  - No
    - Q2: Is your data available is only for level 2 but then aggregated to get level 1 data?
      - Model on Lithuania or Brazil or Germany
    - Q3: Is your data available as separate sources for levels 1 and 2?
      - Model on USA, look at France
    -  Q4: Is some data available only at certain levels?
       - Model on Belgium (see also France)
    - Q5: Are you doing something different from all the others?
      - Look at UK, but this probably isn't what you want to do. 

This approach will let you start with a framework with the parts you need already and you'll be able to see what other classes have done in each function to get an idea of what you need to do for yours.

## How to download data

## How to clean data

### How to clean data when there is only one level

### How to clean data with multiple levels

## How to incrementally implement the prototype class

## How to test the prototype class

*This is a work in progress. Please comment in [this](https://github.com/epiforecasts/covidregionaldata/issues/268) issue if interested in expanding this guide.*

