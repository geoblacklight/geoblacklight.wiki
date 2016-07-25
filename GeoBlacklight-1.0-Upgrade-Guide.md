Blacklight 6 upgrades

# Update Routes
Make sure you update your routes to use the new Blacklight 6 format. GeoBlacklight has also been updated to use a similar format.

https://github.com/sul-dlss/earthworks/pull/308/commits/e646993943cf06bcf40e83483aaf356c152366af

You will probably need to update the names of several of the Blacklight routes. Some of them now use named paths.

https://github.com/sul-dlss/earthworks/pull/308/commits/b577136abf8fc44a157d6ff1c9136d6dafc1e2eb

Also see: https://github.com/projectblacklight/blacklight/releases/tag/v6.0.0 "Routing Changes"

# Update SearchBuilder

If you previously subclassed or created your own SearchBuilder, you may need to change that. If not, you should be ok.

https://github.com/sul-dlss/earthworks/pull/308/commits/0f8cb587dca4da77b623188206bb7a1e40c64d8e

## Updating CatalogController



# Add rsolr to Gemfile

https://github.com/sul-dlss/earthworks/pull/308/commits/7267070a9731a795af5c3a60ce9d4160e6934329

# Add updated settings to file

# Add index config fields to catalog controller