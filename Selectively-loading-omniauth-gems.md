Only using OAuth/OAuth2 and don't want the dependencies needed for OpenID, LDAP, BASIC auth and other unused providers?

In your *Gemfile*, change

    gem 'omniauth'
  
To

    gem 'oa-core', :require => 'omniauth/core'
    gem 'oa-oauth', :require => 'omniauth/oauth'