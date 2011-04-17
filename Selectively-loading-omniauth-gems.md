Only using OAuth/OAuth2 and don't want the dependencies needed for OpenID, LDAP, BASIC auth and other unused providers?

In your *Gemfile*, change

    gem 'omniauth'
  
To

    gem 'oa-core'
    gem 'oa-oauth'

And in your *config/initializers/omniauth.rb* (or somewhere else in your environment), replicate the relevant "require" magic that was found in *omniauth/lib/omniauth.rb*:

    require 'omniauth/core'
    require 'omniauth/oauth'