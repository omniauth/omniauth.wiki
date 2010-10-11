When utilizing the OpenID and Google Apps strategies with OmniAuth, there are a few extra things to keep in mind.

## OpenID Store

You will need to provide some kind of storage solution for the data transferred during the OpenID authentication process. For many hosting providers you could use a simple filesystem store like so:

    require 'openid/store/filesystem'
    use OmniAuth::Strategies::OpenID, OpenID::Store::Filesystem.new('/tmp')

However, for hosting providers that have read-only filesystems (like Heroku) this may not be the case. You will have to find and utilize some other kind of store (for example, [an ActiveRecord Store](http://github.com/cnicolaou/openid_active_record_store)).

## Specifying a Provider

If you want to provide "NASCAR Links" (i.e. logo links that initiate authentication with a specific provider) you can easily do so. Simply add an openid_url parameter to the authentication call. For example, to authenticate people with their Yahoo account, you could send them to `/auth/open_id?openid_url=yahoo.com`. If you would like some free provider buttons, [check out the AuthButtons library](/intridea/authbuttons).

## Google Apps

Google Apps accounts have a special kind of OpenID discovery that is supported by OmniAuth. In order to allow people to log in to your application using Google Apps accounts, simply use the Google Apps strategy:

    use OmniAuth::Strategies::GoogleApps, OpenID::Store::Filesystem.new('/tmp')

When you now send your users to `/auth/google_apps`, OmniAuth will prompt them for their Google Apps domain and then log them in accordingly. If you already know the domain for some reason, you can bypass the prompt by passing it to the URL like so: `/auth/google_apps?domain=somedomain.com`.

### Specifying a Domain

If you're building an app, you may want to utilize Google Apps for the domain to provide a screen to administrative access. One easy way to do this is to provide a special named authentication provider for your company's Google Apps account.

    use OmniAuth::Strategies::GoogleApps, OpenID::Store::Filesystem.new('/tmp'), :name => 'admin', :domain => 'intridea.com'

Now if you send a user to `/auth/admin` it will automatically redirect them to login with their Intridea Google Apps account. Not only that, but your `omniauth.auth` hash will have a `provider` value of "admin" (or whatever else you name it) allowing you to easily find out when someone has logged in with admin priveleges.