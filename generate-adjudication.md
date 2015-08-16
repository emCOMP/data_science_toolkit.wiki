<h2>Function</h2>
Generates adjudication sheets for a rumor, for a specified 'level of adjudication' assigning tweets based on the loads specified in a adjudicator_assignments csv file.

<h2>Usage</h2>
<h3>The two essential things to specify when calling this command are:</h3>

**1. The 'adjudication level' for which to generate sheets.**

There are three 'adjudication levels':

1. Tweets Requiring Adjudication on First-Level Codes Only **'first'**
2. Tweets Requiring Adjudication on Both Levels **'both'**
3. Tweets Requiring Adjudication on Second-Level Codes Only **'second'**

To specify this pass the appropriate string from the list above using the **-al** or **--adjudication_level** parameters:

    python manage_tweets.py generate_adjudication sydneysiege hadley -al 'both'

***

**2. The how many tweets should be assigned to each adjudicator.**

To specify this, you should construct a CSV file using the following format:

    adjudicator,load
    adj_name1, percentage
    adj_name2, percentage
    ...

_This format is the same as the CSV file used for generating coding sheets. Please see [here](https://github.com/emCOMP/data_science_toolkit/wiki/generate_coding#the-two-essential-things-to-specify-when-calling-this-command-are) for more details._
***

By default the csv will be read from:

    data_science_toolkit/package/IO/adjudicator_assignments.csv

But an alternate path can be specified with the **-aa** or **--a_assignement** parameters:

    python manage_tweets.py generate_adjudication sydneysiege hadley -al 'both' -aa /path/to/my.csv

<h2>Output</h2>
The default output folder for the sheets is:
    /data_science_toolkit/package/IO/EXPORT

But an alternate one can be specified using the -p or --export_path option like so:

    python manage_tweets.py generate_adjudication sydneysiege hadley -al 'both' -p /my/custom/path