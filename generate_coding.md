<h1>generate_coding</h1>
Generates coding sheets for a rumor, assigning tweets based on the loads specified in a coder_assignments csv file.

<h2>Usage</h2>
<h3>The two essential things to specify when calling this command are:</h3>

**1. The number of coders which should be assigned to each tweet.**

To specify this simply pass an integer using the **--coders_per** parameter:

    python manage_tweets.py generate_coding sydneysiege hadley --coders_per 2

***

**2. The how many tweets should be assigned to each coder.**

To specify this, you should construct a CSV file using the following format:

    coder,load
    coder_name1, percentage
    coder_name2, percentage
    ...

**percentage** is a decimal representing the percentage of tweets which should be assigned to that coder. For example to assign Jane 30% of the coding, John 30% of the coding and Max 40% of the coding this would be the proper format:

    coder,load
    Jane,0.3
    John,0.3
    Max,0.4

Note: **Please use these header names exactly!**
***

By default the csv will be read from:

    data_science_toolkit/package/IO/coder_assignments.csv

But an alternate path can be specified with the **-ca** or **--coder_assignement** parameters:

    python manage_tweets.py generate_coding sydneysiege hadley -ca /path/to/my.csv --coders_per 2

<h2>Output</h2>
The default output folder for the sheets is:
    /data_science_toolkit/package/IO/EXPORT

But an alternate one can be specified using the -p or --export_path option like so:

    python manage_tweets.py generate_coding sydneysiege hadley --coders_per 2 -p /my/custom/path