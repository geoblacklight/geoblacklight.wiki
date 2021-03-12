To bootstrap a new GeoBlacklight Rails application

    $ DISABLE_SPRING=1 rails new app-name -m https://raw.githubusercontent.com/geoblacklight/geoblacklight/main/template.rb
    
Then:

    $ cd app-name
    $ rake geoblacklight:server
    
## Usage

To deploy your own instances of GeoBlacklight, follow these steps:

1. Build a [Solr](http://lucene.apache.org/solr/) 4.7+ index with [geoblacklight-schema](https://github.com/geoblacklight/geoblacklight/blob/master/schema/geoblacklight-schema.md) documents. The [GeoCombine](https://github.com/OpenGeoMetadata/GeoCombine) project has converters from FGDC and ISO 19139 to GeoBlacklight. You can use these as a starting point to generate GeoBlacklight documents. Also, you can see examples of `geoblacklight.json` Solr documents in Stanford's [OpenGeoMetadata repository](http://github.com/OpenGeoMetadata/edu.stanford.purl) -- for example, [here](https://github.com/OpenGeoMetadata/edu.stanford.purl/blob/master/bc/899/yk/4538/geoblacklight.json).

2. Configure your GeoBlacklight application's `config/blacklight.yml` to point to your Solr index.

3. Configure your `config/environments/` and `app/controllers/catalog_controller.rb` as needed.

4. `rails server` to run GeoBlacklight.