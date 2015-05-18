Welcome to the open-raadsinformatie wiki!

Notes:

* <s>Unlike the open cultuur data and the npo backstage api, raadsinformatie deals with multiple kinds of documents (people, organisations, positions, etc.)</s>
* <s>Grouping them together into one index per document type won't work, because the speech index will be much larger than all the others</s>
* <s>Using multiple document types in the api won't work because of too much code rewriting</s>
* <s>Hence, we use multiple indices per municipality (eg. heerde_people, heerde_positions, etc.)</s>
* <s>Maybe add a small layer on top so we can do things like api.openraadsinformatie.nl/heerde/people etc.</s>
* Use different doc_types, one index per muninpality/whatever
* source difinition should have the doc_type that's used.
* Requires rewriting a bit of the frontend, but that's ok
