```
$smwgDefaultStore = 'SMWSparqlStore';
$smwgSparqlDatabaseConnector = 'fuseki';
$smwgSparqlQueryEndpoint = 'http://localhost:3030/db/query';
$smwgSparqlUpdateEndpoint = 'http://localhost:3030/db/update';
$smwgSparqlDataEndpoint = 'http://localhost:3030/db/data';
$smwgSparqlDefaultGraph = 'http://example.org/mydefaultgraphname';
```

The configuration variable names/structure as per [Help:SPARQLStore/RepositoryConnector/Fuseki](https://www.semantic-mediawiki.org/wiki/Help:SPARQLStore/RepositoryConnector/Fuseki) does not match the assignments in https://github.com/SemanticMediaWiki/SemanticMediaWiki/blob/master/src/SPARQLStore/RepositoryConnectionProvider.php#L103.

HTTP error 22: https://github.com/SemanticMediaWiki/SemanticMediaWiki/blob/master/src/SPARQLStore/RepositoryConnectors/GenericRepositoryConnector.php#L544
See "echo $payload;".