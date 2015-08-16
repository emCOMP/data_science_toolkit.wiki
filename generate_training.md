<h2>Function</h2>
This action generates a sample of tweets from the specified rumor for training, and attempts to use edit distance to ensure a diverse sample by selecting tweets with a high edit distance from each other.

<h2>Usage</h2>
<h3>Parameters:</h3>

**1. How many tweets you would like in the training sample.**

_This parameter is optional, and will default to 80 if it is not passed._

Passed as an integer using the **-ss** or **--sample_size** parameter:

    python manage_tweets.py generate_training sydneysiege hadley -ss 100

***

**2. The minimum edit-distance between each tweet.**

_This parameter is optional, and will default to 40 if it is not passed._

Passed as an integer using the **-ed** or **--edit_distance** parameter:

    python manage_tweets.py generate_training sydneysiege hadley -ed 50

***

<h2>Output</h2>

The default output path for the sample CSV is:
    /data_science_toolkit/package/IO/EXPORT/sample.csv

But an alternate one can be specified using the -p or --export_path option like so:

    python manage_tweets.py generate_training sydneysiege hadley -p my/custom/export/path.csv