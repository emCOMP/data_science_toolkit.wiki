<h2>Function</h2>

Uploads codes from adjudication sheets to the database.

<h2>Usage</h2>

There is no need to combine adjudication sheets into one big sheet. Simply place all of the CSV files into a single directory and call the script. (The script will attempt to only import your CSV files, but it is still recommended that you place your adjudication CSVs and **nothing else** in the directory).

<h3>Parameters:</h3>

By default the CSVs will be read from:

    data_science_toolkit/package/IO/IMPORT


But an alternate path can be specified with the **-ud** or **--upload_dir** parameters:

    python manage_tweets.py upload_adjudication sydneysiege hadley -sd /path/to/my/directory/

**1. The 'adjudication level' for which to generate sheets.** _(required parameter)_

There are three 'adjudication levels':

1. Tweets Requiring Adjudication on First-Level Codes Only **'first'**
2. Tweets Requiring Adjudication on Both Levels **'both'**
3. Tweets Requiring Adjudication on Second-Level Codes Only **'second'**

To specify this pass the appropriate string from the list above using the **-al** or **--adjudication_level** parameters:

    python manage_tweets.py upload_adjudication sydneysiege hadley -al 'both'

***

<h2>Output</h2>
_(No output)_