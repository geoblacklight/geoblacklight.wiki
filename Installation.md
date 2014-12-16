To bootstrap a new GeoBlacklight Rails application

    $ rails new app-name -m https://raw.githubusercontent.com/geoblacklight/geoblacklight/master/template.rb
    
To install Solr (with jetty)

    $ cd app-name
    $ rake jetty:download
    $ rake jetty:unzip
    $ rake geoblacklight:configure_jetty
    
## Usage

To deploy your own instances of GeoBlacklight, follow these steps:

1. Build a [Solr](http://lucene.apache.org/solr/) 4.7+ index with [geoblacklight-schema](http://github.com/geoblacklight/geoblacklight-schema) documents. The geoblacklight-schema project has converters from FGDC or ISO 19139 to MODS and from MODS to GeoBlacklight. You can use these as a starting point to generate GeoBlacklight documents, or use [other means](https://github.com/geoblacklight/geoblacklight-schema/blob/master/examples/generate-example-doc.rb). Also, you can see examples of `geoblacklight.xml` Solr documents in Stanford's [OpenGeoMetadata repository](http://github.com/OpenGeoMetadata/edu.stanford.purl) -- for example, [here](https://github.com/OpenGeoMetadata/edu.stanford.purl/blob/master/bc/899/yk/4538/geoblacklight.xml).

2. Configure your GeoBlacklight application's `config/solr.yml` to point to your Solr index.

3. Configure your `config/environments/` and `app/controllers/catalog_controller.rb` as needed.

4. `rails server` to run GeoBlacklight.