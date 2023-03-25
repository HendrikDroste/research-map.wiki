![Meilisearch_overview.drawio](uploads/33c0ca982805e35dd34d93780fe2f812/Meilisearch_overview.drawio.png)

The script [set_up_search](https://zivgitlab.uni-muenster.de/ml-de/teaching/ps-research-map/-/blob/develop/Meilisearch/set_up_search.py) gets all publications that are displayed on the website, prepares and inserts them into the search index. The preparation script for the Meilisearch performs the following tasks:

1. Delete the current index
2. Create a new index
3. Get all publications
4. Replace NaN Values with empty strings
5. Add documents to new search index
6. Set sortable and filterable attributes

While Meilisearch can perform asynchronous tasks, we created the function `wait_for_execution` to synchronize the task. This is done because for some tasks, it is necessary that the previous task has been finished. For example, it is necessary that all documents have been added to the index before the sortable and filterable attributes are set.

Sources:\
[https://github.com/meilisearch/meilisearch/blob/main/assets/logo.svg](https://github.com/meilisearch/meilisearch/blob/main/assets/logo.svg)\
[https://brandfolder.com/mongodb/presskit#!asset/9qktttk4thjb7345xr6fk5rh](https://brandfolder.com/mongodb/presskit#!asset/9qktttk4thjb7345xr6fk5rh)\[https://commons.wikimedia.org/wiki/File:Python-logo-notext.svg](https://commons.wikimedia.org/wiki/File:Python-logo-notext.svg)\
[https://confluence.uni-muenster.de/display/CRISWWU?preview=/56850389/92434803/CRIS_Logo_small.jpg](https://confluence.uni-muenster.de/display/CRISWWU?preview=/56850389/92434803/CRIS_Logo_small.jpg)