## Simple Architecture
One great thing about GeoBlacklight is that it's vanilla installation is simple and does not require any external services. The 3 deployment requirements include:
 1. Your GeoBlacklight Application (Ruby on Rails). For information about deploying a Ruby on Rails application checkout [this guide](https://gorails.com/deploy/ubuntu/14.04).
 2. An Apache Solr server. This can be on the same server as the GeoBlacklight application or somewhere else. You can even use hosted Solr.
 3. A database. You can configure several different databases for use with Ruby on Rails. PostgreSQL and MySQL seem to be the most popular options.
![simple architecture](http://geoblacklight.org/images/simple-architecture.png)

## Advanced Architecture

![advanced architecture](http://geoblacklight.org/images/advanced-architecture.png)