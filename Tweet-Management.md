<h2>Usage:</h2>
    python manage_tweets.py EVENT RUMOR ACTION --options

<h2>Example:</h2>
    python manage_tweets.py sydneysiege hadley generate_training -ss 80

This will generate a training sheet for the Hadley rumor containing 80 tweets.

***

<h2>Available Actions:</h2>

* **compress:** Locates all unique tweets by mapping duplicate tweets and retweets to an original tweet, and storing these mappings in a rumor_compression database.

* **generate_training:**
Generates a sample of tweets from the specified rumor for training.

* **[generate_coding](https://github.com/emCOMP/data_science_toolkit/wiki/generate_coding):**
Generates coding sheets for the specified rumor, assigning tweets based on the loads specified in a coder_assignments csv file.

* **generate_adjudication:**
Generates adjudication sheets for the specified level of codes (first-level codes only, both, or second-level codes only).

* **upload_adjudication:**
Uploads adjudication sheets to the database.

* **propagate_codes:**
Propagates codes from the code_comparison database to the event database. (Applies codes from each unique tweet to all duplicates of that tweet).