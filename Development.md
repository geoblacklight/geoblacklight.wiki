To install a development instance of GeoBlacklight follow these instructions.

Clone the repository

    git clone git@github.com:geoblacklight/geoblacklight.git

Download and configure `jetty` to run Solr

    rake jetty:download jetty:unzip
    rake geoblacklight:configure_jetty

Create a test app (created at `.internal_test_app`)

    rake engine_cart:generate

Boot `jetty`

    rake jetty:start

Boot GeoBlacklight test app

    cd .internal_test_app
    rake geoblacklight:solr:seed # to load sample documents into jetty Solr instance
    rails server

Run tests

    rake ci
