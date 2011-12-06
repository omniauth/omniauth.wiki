# FAQ

## How to fix OAuth::Unauthorized error for Twitter provider?

You need to set Callback URL in Twitter settings. Example configuration for development environment can look like:

```
http://127.0.0.1:3000/auth/twitter/callback
```

The error might also be due to your server time being out of sync with the time on twitters server.

## Rails session is clobbered after callback on OpendID providers

OpenId callbacks are sent using POST request, so remember to disable forgery protection for given action, otherwise session will be clobbered by rails.

## Problems with CA certificates during OpenID request (google, yahoo)

If you see warning like this one:
`WARNING: making https request to https://www.google.com/accounts/o8/id?id=someid without verifying server certificate; no CA path was specified`

You can fix it by adding code to omniauth configuration:

```ruby
require "openid/fetchers"
OpenID.fetcher.ca_file = "/etc/ssl/certs/ca-certificates.crt"
```

Change certificate path if you need.