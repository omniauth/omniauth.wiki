<h2>Releases</h2>

* [Version 0.2.2](https://github.com/intridea/omniauth/compare/v0.2.1...v0.2.2) (April 16, 2011)

<h3 id='version_0_2_1'>0.2.1 (April 5, 2011)</h3>

Some community additions, bugfixes, and a Salesforce OAuth2 strategy. [Detailed log here](https://github.com/intridea/omniauth/compare/v0.2.0...v0.2.1)

<h3 id='version_0_2_0'>0.2.0 (March 11, 2011)</h3>

It's been a long, long, very very long road to get to 0.2.0 but it's finally here. From here one out, patch versions will be released much more frequently and there won't be interminable betas leading up to a new release.

#### API Changes

There are, well, a lot of API changes since 0.1.6. The wiki has been oriented to 0.2.0 for some time so the information there should be accurate, but here are some changes of particular note:

* OmniAuth calls through to the app before running the `request_phase` and renders the app's response if the status is non-404. This may break some setups.
* [[Dynamic Providers]] are now nicely supported via the [[Setup Phase]].
* [[Integration Testing]] modes have been added for easy Cuking.
* By popular request, OmniAuth now thinks about [[Saving User Location]]
* The failure proc is now Rack-compliant and sets keys.
* Much, much more.

#### Providers (Since 0.1.6)

* Bit.ly
* DailyMile
* Doit.im
* Flickr
* GoodReads
* Gowalla
* Hyves
* Identi.ca
* Instagram
* Instapaper
* Meetup
* Miso
* Netflix
* SmugMug
* SoundCloud
* TradeMe
* TripIt
* Vimeo
* YouTube

<h3 id='version_0_2_0_beta1'>0.2.0.beta1 (November 29, 2010)</h3>

#### API Changes

* The `on_failure` block now conforms to the Rack spec (meaning it takes only one argument, the Rack environment). Instead of passing the message key along, OmniAuth now sets `omniauth.error.type` and `omniauth.error.strategy` instead.
* All strategies must accept an options hash as their last argument. This paves the way for univeral options including:
  * `:callback_path`: specify a custom path for this strategy's callback.
  * `:prefix_path`: specify a custom prefix for this strategy.
  * `:request_path`: specify a custom request path for this strategy.

#### New Providers

* [SmugMug](http://smugmug.com) [#78](https://github.com/intridea/omniauth/issues/closed#issue/78)

##### Bug Fixes

* Identi.ca strategy now has uid set. [#104](https://github.com/intridea/omniauth/issues/closed#issue/104)
* LinkedIn uses `'name'` key instead of `:name`. [#98](https://github.com/intridea/omniauth/issues/closed#issue/98)
* Attribute Exchange OpenID name is now stripped to give proper blank. [#103](https://github.com/intridea/omniauth/issues/closed#issue/103)
* URL field doesn't force validation anymore on OpenID form. [#106](https://github.com/intridea/omniauth/issues/closed#issue/106)
* Cleanup to LDAP and enterprise strategies. [#105](https://github.com/intridea/omniauth/issues/closed#issue/105)
* Dopplr now retrieves basic user info. [#102](https://github.com/intridea/omniauth/issues/closed#issue/102)

#### New Features

* Pull in LinkedIn profile URL. [#81](https://github.com/intridea/omniauth/issues/closed#issue/81)
* Better support for Facebook iFrame applicaitons. [#75](https://github.com/intridea/omniauth/issues/closed#issue/75)
* E-Mail and profile image added to Facebook `user_info`. [#85](https://github.com/intridea/omniauth/issues/closed#issue/85)
* OAuth 1.0 support in addition to 1.0a
* Everything can now be initialized with a self-yielding block instead of arguments. [#56](https://github.com/intridea/omniauth/issues/closed#issue/56)
* All defined strategies are accessible via `OmniAuth.strategies`
* All strategies can define custom `:callback_path` and `:prefix_path` in options.
* Call app before running `request_phase` for run-time config. [#62](https://github.com/intridea/omniauth/issues/closed#issue/62)
* Support mobile, authorize etc. in Foursquare and Twitter. [#29](https://github.com/intridea/omniauth/issues/closed#issue/29), [#36](https://github.com/intridea/omniauth/issues/closed#issue/36), [#40](https://github.com/intridea/omniauth/issues/closed#issue/40)

#### Refactors, Etc.

* The `on_failure` block now conforms to Rack SPEC. [#55](https://github.com/intridea/omniauth/issues/closed#issue/55)
* Now utilizing RSpec 2.0

<h3 id='version_0_1_6'>0.1.6 (October 25, 2010)</h3>

#### New Providers

* [SoundCloud](http://soundcloud.com)
* [Meetup](http://meetup.com) [#66](https://github.com/intridea/omniauth/issues/closed#issue/66)

#### Bug Fixes

* Raise oauth2 gem dependency version. [#70](https://github.com/intridea/omniauth/issues/closed#issue/70) [#71](https://github.com/intridea/omniauth/issues/closed#issue/71) [#72](https://github.com/intridea/omniauth/issues/closed#issue/72)
* Fixed broken URL encoding in Ruby 1.9x

#### Other

* Added LICENSE. [#64](https://github.com/intridea/omniauth/issues/closed#issue/64)

<h2 id='version_0_1_5'>0.1.5 (October 19, 2010)</h2>

#### New Providers

* [TripIt](http://www.tripit.com) [#60](https://github.com/intridea/omniauth/issues/closed#issue/60)
* [Dopplr](http://www.dopplr.com) [#60](https://github.com/intridea/omniauth/issues/closed#issue/60)

#### Bug Fixes

* Better OAuth2 error checking for Facebook. [#58](https://github.com/intridea/omniauth/issues/closed#issue/58)
* Don't delete options from OpenID strategy. [#61](https://github.com/intridea/omniauth/issues/closed#issue/)

#### New Features

* LDAP authentication is now correctly utilizing SASL.
* Improvements to documentation and release process, documentation now powered by YARD and [available online](http://intridea.github.com/omniauth).

<h3 id='version_0_1_4'> 0.1.4 (October 12, 2010)</h3>

#### New Providers

* [Identi.ca](http://identi.ca/) [#45](https://github.com/intridea/omniauth/issues/closed#issue/45)

#### New Features

* Easy means of creating specific OpenID providers. [#47](https://github.com/intridea/omniauth/issues/closed#issue/50)

#### Bug Fixes

* OAuth2 strategy checks for errors in callback URI. [#48](https://github.com/intridea/omniauth/issues/closed#issue/48)
* Google Apps discovery performed **after** regular discovery. [#50](https://github.com/intridea/omniauth/issues/closed#issue/50)
* `Gemfile.lock` no longer under source control. [#39](https://github.com/intridea/omniauth/issues/closed#issue/39)
* `Content-Type` header added to redirect to conform with Rack SPEC. [#46](https://github.com/intridea/omniauth/issues/closed#issue/46)

<h3 id='version_0_1_3'>0.1.3 (October 11, 2010)</h3>

* The `rack.auth` parameter is deprecated in favor of `omniauth.auth` (will be removed in 0.2.0). [#37](https://github.com/intridea/omniauth/issues/unreads#issue/37)
* The `rack.auth.error` parameter is deprecated in favor of `omniauth.error`.
* Fixed ArgumentError preventing proper usage of OpenID strategy.
* Added [Gowalla](http://www.gowalla.com/) OAuth 2.0 support.
* Provide exception information on authentication failure.

<h3 id='version_0_1_2'>0.1.2 (October 6, 2010)</h3>

* Fixed OAuth strategy providing the auth hash in the params instead of the Rack environment.
* Added a prompt for Google Apps domain when not specified explicitly.
* Removed all traces of params-based auth hash (for security purposes).

<h3 id='version_0_1_1'>0.1.1 (October 4, 2010)</h3>

* Added LDAP support. (thanks, Ping Yu)

<h3 id='version_0_1_1'>0.1.0</h3>

* Added Foursquare support.
* Rewrote README documentation.
