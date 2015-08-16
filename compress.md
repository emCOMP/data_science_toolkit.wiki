<h2>Function</h2>
Searches through all of the tweets for a given rumor and determines which tweets are duplicates of one another, then creates new collection in the rumor_compression database to store the unique-to-duplicate mappings.

<h2>Usage</h2>

**It not generally necessary to compress a database manually by using this action** (if the rumor has not been compressed when generating training or coding sheets it will be compressed automatically). This action is provided in the unusual case that manual compression is required.

This action does not require any additional parameters, simply call the script passing the ACTION, EVENT, and RUMOR as normal:

    python manage_tweets.py compress sydneysiege hadley

<h2>Output</h2>

_(No output)_