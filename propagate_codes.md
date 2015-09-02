<h2>Function</h2>
Propagates codes into the database after the tweets have been manually coded and adjudicated. This applies all codes from each unique tweet to the duplicates in the database.

<h2>Usage</h2>
After all 3 levels of adjudication sheets have been coded and uploaded to the database, they can be propagated using the action "propagate_codes"

This action does not require any additional parameters, simply call the script passing the ACTION, EVENT, and RUMOR as normal:

    python manage_tweets.py propagate_codes china_explosion china_pentagon

<h2>Output</h2>

_(No output)_