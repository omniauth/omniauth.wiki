<h2 id='version_0_1_5'>0.1.5 (October 19, 2010)</h2>

### New Providers

* [TripIt](http://www.tripit.com) [#60](http://github.com/intridea/omniauth/issues/closed#issue/60)
* [Dopplr](http://www.dopplr.com) [#60](http://github.com/intridea/omniauth/issues/closed#issue/60)

### Bug Fixes

* Better OAuth2 error checking for Facebook. [#58](http://github.com/intridea/omniauth/issues/closed#issue/58)
* Don't delete options from OpenID strategy. [#61](http://github.com/intridea/omniauth/issues/closed#issue/)

### New Features

* LDAP authentication is now correctly utilizing SASL.
* Improvements to documentation and release process, documentation now powered by YARD and [available online](http://intridea.github.com/omniauth).

<h2 id='version_0_1_4'> 0.1.4 (October 12, 2010)</h2>

### New Providers

* [Identi.ca](http://identi.ca/) [#45](http://github.com/intridea/omniauth/issues/closed#issue/45)

### New Features

* Easy means of creating specific OpenID providers. [#47](http://github.com/intridea/omniauth/issues/closed#issue/50)

### Bug Fixes

* OAuth2 strategy checks for errors in callback URI. [#48](http://github.com/intridea/omniauth/issues/closed#issue/48)
* Google Apps discovery performed **after** regular discovery. [#50](http://github.com/intridea/omniauth/issues/closed#issue/50)
* `Gemfile.lock` no longer under source control. [#39](http://github.com/intridea/omniauth/issues/closed#issue/39)
* `Content-Type` header added to redirect to conform with Rack SPEC. [#46](http://github.com/intridea/omniauth/issues/closed#issue/46)

<h2 id='version_0_1_3'>0.1.3 (October 11, 2010)</h2>

* The `rack.auth` parameter is deprecated in favor of `omniauth.auth` (will be removed in 0.2.0). [#37](http://github.com/intridea/omniauth/issues/unreads#issue/37)
* The `rack.auth.error` parameter is deprecated in favor of `omniauth.error`.
* Fixed ArgumentError preventing proper usage of OpenID strategy.
* Added [Gowalla](http://www.gowalla.com/) OAuth 2.0 support.
* Provide exception information on authentication failure.

<h2 id='version_0_1_2'>0.1.2 (October 6, 2010)</h2>

* Fixed OAuth strategy providing the auth hash in the params instead of the Rack environment.
* Added a prompt for Google Apps domain when not specified explicitly.
* Removed all traces of params-based auth hash (for security purposes).

<h2 id='version_0_1_1'>0.1.1 (October 4, 2010)</h2>

* Added LDAP support. (thanks, Ping Yu)

<h2 id='version_0_1_1'>0.1.0</h2>

* Added Foursquare support.
* Rewrote README documentation.
