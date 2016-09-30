**For each period (2007-2013 / 2014-2020) I have two completely different kinds of files, extraction methods, column names, etc. Am I supposed to create two different .yaml files describing each source?**

No, if it's the same web portal, one description file is enough. Just specify 2 resources inside the same file.

**What about encoding problems (i.e., Greek alphabet)? One of the files has just the column names both in Greek and English, but the rest of the .csv is illegible unless you have got the right set up.**

Encoding problems are only relevant for `csv` formats. Don't worry about the fact that you may not be able to detect the correct encoding yourself. That will be taken care of when the file gets ingested into the pipeline. 

**Regarding the description of the columns' data-types, how do I categorize them when there are mixed data-types in the same column (i.e., dates that are sometimes stored as dates and sometimes as string/text)?**

Please always specify dates as a dates. They will be parsed.