To bootstrap a new GeoBlacklight Rails application

    $ rails new app-name -m https://raw.githubusercontent.com/geoblacklight/geoblacklight/master/template.rb
    
To install Solr (with jetty)

    $ cd app-name
    $ rake jetty:download
    $ rake jetty:unzip
    $ rake geoblacklight:configure_jetty
    

## Usage

For a non-development instance:

1. Populate a Solr 4.7 index with [geoblacklight-schema](http://github.com/geoblacklight/geoblacklight-schema) documents
2. Configure your GeoBlacklight application's `config/solr.yml` to point to the Solr index
3. Configure your `config/environments` and `app/controllers/catalog_controller.rb`
4. `rails server` to run GeoBlacklight
