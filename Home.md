Welcome to the open-raadsinformatie wiki!

Notes:

* Unlike the open cultuur data and the npo backstage api, raadsinformatie deals with multiple kinds of documents (people, organisations, positions, etc.)
* Grouping them together into one index per document type won't work, because the speech index will be much larger than all the others
* Using multiple document types in the api won't work because of too much code rewriting
* Hence, we use multiple indices per municipality (eg. heerde_people, heerde_positions, etc.)
* Maybe add a small layer on top so we can do things like api.openraadsinformatie.nl/heerde/people etc.
