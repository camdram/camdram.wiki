Elasticsearch (https://www.elastic.co/) is used by Camdram as the backend for its search features. It uses FOSElasticBundle (https://github.com/FriendsOfSymfony/FOSElasticaBundle). It hooks into Camdram in two ways:

 * There's a listener which listens into all Doctrine insert/update/delete queries, and syncs the changes to the Elasticsearch data store. The configuration parameter `search_enable_listeners` can be used to disable this feature.
 * The autocomplete feature queries Elasticsearch to get its results.

The search index mapping config can be found at https://github.com/camdram/camdram/blob/master/app/config/elasticsearch.yml, which can be read in conjuction with:
 * https://github.com/FriendsOfSymfony/FOSElasticaBundle/blob/4.x/Resources/doc/setup.md
 * https://www.elastic.co/guide/en/elasticsearch/reference/5.6/mapping.html

The Controller for the /search URL can be found at https://github.com/camdram/camdram/blob/master/src/Acts/CamdramBundle/Controller/SearchController.php

## Related configuration parameters
The following configuration parameters can be chagned in app/config/parameters.yml:
 * `search_namespace`: Can be used to set up multiple search indexes on the same server (if multiple instances of Camdram are being hosted). Defaults to `camdram`
 * `search_enable_listeners`: If set to `true`, insertions, modifications and deletions to shows, people, societies and venues are automatically synchronized to the search index using a Doctrine listener. This is set to `false` on new checkouts to ease setup. The index can alternatively be populated manually (see below).

## Setting up Elasticsearch
Camdram currently runs on Elasticsearch 5.6. Installation instructions for Debian-based distros can be found at https://www.elastic.co/guide/en/elasticsearch/reference/5.6/deb.html.

## 'Populate' command
If the Elasticsearch data store is out of sync with the DB (e.g. if you've just imported a dump of the database using phpMyAdmin or something), then you can run `php app/console fos:elastica:populate`, which automatically clears the datastore and re-populates it with current data from the database.

Note that doing this on production results in a few minutes of search downtime.

## Filters
Certain entity types have a 'indexable_callback:' defined in elasticsearch.yml. This refers to a function on the entity which can be called to determine whether the object should be stored in the search index. E.g. for the Show entity, the function returns false if the show has not been authorised.

## Troubleshooting
* `curl -X DELETE 'http://localhost:9200/_all'` blanks the stored data entirely. It can then be re-populated as above. This has helped when Antigone's filesystem filled up, resulting in corruption to Elasticsearch's data.