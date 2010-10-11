## 0.1.3 (October 11, 2010)

* The `rack.auth` parameter is deprecated in favor of `omniauth.auth` (will be removed in 0.2.0).
* The `rack.auth.error` parameter is deprecated in favor of `omniauth.error`.
* Fixed ArgumentError preventing proper usage of OpenID strategy.
* Added [Gowalla](http://www.gowalla.com/) OAuth 2.0 support.
* Provide exception information on authentication failure.

## 0.1.2 (October 6, 2010)

* Fixed OAuth strategy providing the auth hash in the params instead of the Rack environment.
* Added a prompt for Google Apps domain when not specified explicitly.
* Removed all traces of params-based auth hash (for security purposes).

## 0.1.1 (October 4, 2010)

* Added LDAP support. (thanks, Ping Yu)

## 0.1.0

* Added Foursquare support.
* Rewrote README documentation.