# Sourcing datasets

The goal of the sourcing step is not to download the data, rather to describe it. 

## Step 1: create a new GitHub branch

Create a new branch from master. If you don't know what I'm taking about, watch Bela's videos: [Github Tutorial #1 - intro, account creation, web interface](https://www.youtube.com/watch?v=6lGItUBUK5s&feature=youtu.be) and [Github Tutorial #2 - github desktop app, first look at our repository ](https://www.youtube.com/watch?v=YpON-C9V884).

## Step 2: Assign the matching issue to yourself

Go to the [issue tracker](https://github.com/os-data/eu-structural-funds/issues?utf8=%E2%9C%93&q=is%3Aissue%20is%3Aopen%20label%3Asourcing) and assign yourself the relevant issue.

## Step 3: Create a regional dataset folder if necessary

Most of the source folders have been created already. If a regional folder is missing, make sure you use *NUTS* nomenclature found on [Eurostat](http://ec.europa.eu/eurostat/portal/page/portal/nuts_nomenclature/introduction). All you can find the codes in the `geography` folder in the file [`geocodes.nuts.csv`](https://github.com/os-data/eu-structural-funds/blob/master/geography/geocodes.nuts.csv). For example:

```
data/
data/de/DE4         # Source folder for Brandenburg 
data/de/DE3         # Source folder for Berlin
```

### Step 4: Copy paste the description file

First, copy and paste the [`source.description.yaml`](https://github.com/os-data/eu-structural-funds/blob/master/specifications/source.description.yaml) file inside your country or regional folder. 

2. Step 5: Describe the data source

This is the main part. This step involves research. Fill in the file as best you can.If you have any questions, please ask them in the [Slack Source Squad channel](https://alleusubsidydata.slack.com/messages/source-squad/). If yo

3. Step 5: Provide feedback

The sourcing protocol, especially the `source.description.yaml` file is a work in progress. If you have any suggestions, feedback, complaints, please write a comment in issue #97 called [Feedback on the sourcing process](https://github.com/os-data/eu-structural-funds/issues/97).

Last, __name__ your datapackage by year. So if your dataset covers 2013 and 2014, your filename will be called `2013.2014.raw.json`. Okay, so by now, you've probably got a folder that looks like this:

```
README.md                      
original_raw_data_filename.xlsx      # If you managed to download the data  
more_useful_information.pdf          # Optional
2013.2014.raw.json                   # Points to .xlsx but could point online
```

