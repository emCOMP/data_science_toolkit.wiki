<h2>Function</h2>

Adds codes from each individual's coding sheet to the database before the adjudication process can begin.

<h2>Usage</h2>

There is no need to combine coding sheets into one big sheet. Place all of the CSV files into a single directory and call the script. The script will attempt to only import your CSV files, but it is beneficial to have **only** the coding sheets in the import folder and nothing else.

<h3>Parameters:</h3>

By default the CSVs will be read from:

    data_science_toolkit/package/IO/IMPORT

This action does not require any additional parameters, simply call the script passing the ACTION, EVENT, and RUMOR as normal:

    python manage_tweets.py upload_coding china_explosion china_pentagon

<h2>Output</h2>
_(No output)_