To install a development instance of GeoBlacklight follow these instructions.

Clone the repository

    git clone git@github.com:geoblacklight/geoblacklight.git

Create a test app (created at `.internal_test_app`)
    
    cd geoblacklight/
    rake engine_cart:generate

Boot GeoBlacklight test app

    rake geoblacklight:server

Run tests

    rake ci
