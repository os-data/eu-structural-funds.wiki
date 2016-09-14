# Sourcing datasets

## Objective

The goal of the sourcing step is not to download the data, rather to **describe** it. 

## Basic steps

### Step 1: create a new GitHub branch

Create a new branch from master. If you don't know what I'm taking about, watch Bela's _awesome_ videos: 

1. [Github Tutorial #1 - intro, account creation, web interface](https://www.youtube.com/watch?v=6lGItUBUK5s&feature=youtu.be)
2. [Github Tutorial #2 - github desktop app, first look at our repository ](https://www.youtube.com/watch?v=YpON-C9V884).

### Step 2: assign yourself an issue

Go to the [issue tracker](https://github.com/os-data/eu-structural-funds/issues?utf8=%E2%9C%93&q=is%3Aissue%20is%3Aopen%20label%3Asourcing) and assign yourself the relevant issue.

### Step 3: create a regional folder (if necessary)

Most of the source folders have been created already. If a regional folder is missing, make sure you use *NUTS* nomenclature found on [Eurostat](http://ec.europa.eu/eurostat/portal/page/portal/nuts_nomenclature/introduction). All you can find the codes in the `geography` folder in the file [`geocodes.nuts.csv`](https://github.com/os-data/eu-structural-funds/blob/master/geography/geocodes.nuts.csv). For example:

```
data/
data/de/DE4         # Source folder for Brandenburg 
data/de/DE3         # Source folder for Berlin
```
### Step 4: copy paste the description file

First, copy and paste the [`source.description.yaml`](https://github.com/os-data/eu-structural-funds/blob/master/specifications/source.description.yaml) template file inside your country or regional folder. The easiest way to do that is to 

1. open the [raw file contents](https://github.com/os-data/eu-structural-funds/raw/master/specifications/source.description.yaml) to copy the contents
2. create a new file on your branch with exactly the same name
3. edit the file directly online (the pencil icon)
4. paste the template contents inside
5. modify the template to your liking

### Step 5: describe the data source

This is the main part. This step involves research. Fill in the template file as best you can.If you have any questions, please ask them in the [Slack Source Squad channel](https://alleusubsidydata.slack.com/messages/source-squad/). 

### Step 6: provide feedback

The sourcing protocol, especially the `source.description.yaml` file is a work in progress. If you have any suggestions, feedback, complaints, please write a comment in [issue #97](https://github.com/os-data/eu-structural-funds/issues/97).