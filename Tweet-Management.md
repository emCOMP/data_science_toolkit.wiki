<h2>Purpose</h2>
Manages the movement of tweets through the qualitative coding pipeline.

<h2>Usage</h2>

All built-in tweet management functionality can be accessed through the **manage_tweets.py** script located in:

    data_science_toolkit/package/manage_tweets.py

The script should be called from the terminal, passing parameters to the script like so:

    python manage_tweets.py ACTION EVENT RUMOR --other_options

**ACTION** is one of the available actions listed [below](https://github.com/emCOMP/data_science_toolkit/wiki/Tweet-Management#available-actions).

**EVENT** is the event name (this must be the same as the database name for the event).

**RUMOR** is the name of the rumor (must match the rumor name in the database).

**--other_options** is any number of extra parameters. (These options are specific to each action so please see the wiki-page/documentation for your desired action for more information).

<h3>Example</h3>
    python manage_tweets.py generate_training sydneysiege hadley -ss 80

This will generate a training sheet for the Hadley rumor containing 80 tweets.

***

<h2>Available Actions:</h2>

* **[compress](https://github.com/emCOMP/data_science_toolkit/wiki/compress):** Locates all unique tweets by mapping duplicate tweets and retweets to an original tweet, and storing these mappings in a rumor_compression database.

* **[generate_training](https://github.com/emCOMP/data_science_toolkit/wiki/generate_training):**
Generates a sample of tweets from the specified rumor for training.

* **[generate_coding](https://github.com/emCOMP/data_science_toolkit/wiki/generate_coding):**
Generates coding sheets for the specified rumor, assigning tweets based on the loads specified in a coder_assignments csv file.

* **[generate_adjudication](https://github.com/emCOMP/data_science_toolkit/wiki/generate-adjudication):**
Generates adjudication sheets for the specified level of codes (first-level codes only, both, or second-level codes only).

* **[upload_adjudication](https://github.com/emCOMP/data_science_toolkit/wiki/upload_adjudication):**
Uploads adjudication sheets to the database.

* **[propagate_codes](https://github.com/emCOMP/data_science_toolkit/wiki/propagate_codes):**
Propagates codes from the code_comparison database to the event database. (Applies codes from each unique tweet to all duplicates of that tweet).

* **[upload_coding](https://github.com/emCOMP/data_science_toolkit/wiki/upload_coding):**
Uploads the codes after each coder has finished with their individual sheet. This must be done before the adjudication sheets can be created.