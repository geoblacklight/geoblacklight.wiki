# Blacklight 7 upgrades

## Update CatalogController
Release 2.0 now provides adopters with the ability to request JSON representations of Solr Documents using the  path `/catalog/:id/raw`

This is enabled within the `CatalogController` by setting `config.raw_endpoint.enabled` to `true`:
```ruby
  configure_blacklight do |config|

    # Ensures that JSON representations of Solr Documents can be retrieved using
    # the path /catalog/:id/raw
    # Please see https://github.com/projectblacklight/blacklight/pull/2006/
    config.raw_endpoint.enabled = true

    ## Default parameters to send to solr for all search-like requests. See also SolrHelper#solr_search_params
    ## @see https://lucene.apache.org/solr/guide/6_6/common-query-parameters.html
    ## @see https://lucene.apache.org/solr/guide/6_6/the-dismax-query-parser.html#TheDisMaxQueryParser-Theq.altParameter
    config.default_solr_params = {
```
