Symfony supports multiple 'environments', which contain slightly different configurations to suit different use-cases. They are accessed using different PHP files in the 'web' folder. Camdram has 3 set up:

 * **Development** (app_dev.php) which is designed to be used when working on Camdram's source code. It parses the configuration files on every request and assets (javascript and css files) are served un-minified to ease development. It also includes a helpful toolbar at the bottom of the page which contains useful information including the route matched by the current page and the number of SQL queries run.
 * **Production** (app.php or /) contains various optimisations to make Camdram run faster in production (e.g. it stores a serialized PHP version of the config files and Twig templates, and does less verbose logging). It also uses minified and bundled version of the CSS and JS files.
 * **Testing** (app_test.php) should never need to be run manually, but it is used when running tests ([see more info about Camdram's tests](https://github.com/camdram/camdram/wiki/Running-and-creating-tests)). It uses an in-memory SQLite database for speed and disables e-mail delivery.

When using the Symfony console (`php app/console`) the `--env` flag can be used to run the command in a different environment (it defaults to 'dev'). E.g. `php app/console cache:clear --env=prod`

The environments are configured using YAML files in the 'app' folder. config.yml contains the default configuration, and one of config_prod.yml, config_dev.yml and config_test.yml is loaded to override certain values. There is also a routing_dev.yml and a routing_test.yml which contains routing changes in the dev and test environments (e.g. it disables the HTTPS requirement for login routes)

## Resetting the production environment
As mentioned above, many changes to the source code do not take effect automatically in the production environment for reasons of efficiency. The following commands must be run (e.g. when doing a release on Tiberius):

Clear the cache: `php app/console cache:clear --env=prod`

Regenerate a serialization of the routing used to generate URLs in Javascript: `php app/console fos:js-routing:dump --env=prod`

Bundle and minify the JS and CSS assets: `php app/console assetic:dump --env=prod`