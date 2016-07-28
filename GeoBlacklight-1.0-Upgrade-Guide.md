# Blacklight 6 upgrades

## Update Routes
Make sure you update your routes to use the new Blacklight 6 format. GeoBlacklight has also been updated to use a similar format.

https://github.com/sul-dlss/earthworks/pull/308/commits/e646993943cf06bcf40e83483aaf356c152366af

You will probably need to update the names of several of the Blacklight routes. Some of them now use named paths.

https://github.com/sul-dlss/earthworks/pull/308/commits/b577136abf8fc44a157d6ff1c9136d6dafc1e2eb

Also see: https://github.com/projectblacklight/blacklight/releases/tag/v6.0.0 "Routing Changes"

## Add rsolr to Gemfile

Blacklight now requires this to be specified in a consuming application's `Gemfile`

https://github.com/sul-dlss/earthworks/pull/308/commits/7267070a9731a795af5c3a60ce9d4160e6934329

# GeoBlacklight updates

## Update SearchBuilder

If you previously subclassed or created your own SearchBuilder, you may need to change that. If not, you should be ok.

https://github.com/sul-dlss/earthworks/pull/308/commits/0f8cb587dca4da77b623188206bb7a1e40c64d8e

## Add updated settings to file

New settings have been added to the GeoBlacklight `settings.yml` file. New settings include:
 - metadata fields can now be set and customized
 - Options for the Leaflet map can now be applied via settings

https://github.com/sul-dlss/earthworks/pull/308/commits/ce6af29599ca28b01c96f65235369311d3770dfc

## Updating CatalogController

Update your catalog_controller.rb file to:

 - Use the `Geoblacklight::DocumentPresenter`

```ruby
config.index.document_presenter_class = Geoblacklight::DocumentPresenter
```

 - Use the newly configured Solr fields from the `settings.yml` file (optional).
 - Use the autocomplete feature from Blacklight

```ruby
    # Configuration for autocomplete suggestor
    config.autocomplete_enabled = true
    config.autocomplete_path = 'suggest'
```

## Schema updates

The Solr `schema.xml` file now [uses](https://github.com/geoblacklight/geoblacklight/blob/master/schema/solr/conf/schema.xml#L3) `layer_slug_s` as the primary key for the index. Since we deprecated the `uuid` field in the schema, we recommend rebuilding your Solr index with the latest `schema.xml` configuration.