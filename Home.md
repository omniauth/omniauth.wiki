1. 1. 1. 1. `_`**## ## ## # ![OmniAuth Logo](http://omniauth.github.io/omniauth/img/logo.png)**`_`


1. 1. 1. 1. `_`**## ## ## # OmniAuth is a Ruby authentication framework**`_`
1. 1. 1. 1. `_`**## ## ## # *****`_`
1. 1. 1. 1. `_`**## ## ## #  aimed to abstract away the difficulties of working with various types of authentication providers. It is meant to be hooked up to just about any system, from social networks to enterprise systems to simple username and password authentication.**`_`

1. 1. 1. 1. `_`**## ## ## # ## Getting Started**`_`

1. 1. 1. 1. `_`**## ## ## # To use OmniAuth in a project with a Gemfile, just add each of the strategies you want to use individually:**`_`

1. 1. 1. 1. `_`**## ## ## # ```ruby**`_`
1. 1. 1. 1. `_`**## ## ## # gem 'omniauth-github', github: 'intridea/omniauth-github'**`_`
1. 1. 1. 1. `_`**## ## ## # gem 'omniauth-openid', github: 'intridea/omniauth-openid'**`_`
1. 1. 1. 1. `_`**## ## ## # ```**`_`

1. 1. 1. 1. `_`**## ## ## # Now you can use the `OmniAuth::Builder` Rack middleware to build up your list of OmniAuth strategies for use in your application:**`_`

1. 1. 1. 1. `_`**## ## ## # ```ruby**`_`
1. 1. 1. 1. `_`**## ## ## # use OmniAuth::Builder do**`_`
1. 1. 1. 1. `_`**## ## ## #   provider :github, ENV['GITHUB_KEY'], ENV['GITHUB_SECRET']**`_`
1. 1. 1. 1. `_`**## ## ## #   provider :openid, store: OpenID::Store::Filesystem.new('/tmp')**`_`
1. 1. 1. 1. `_`**## ## ## # end**`_`
1. 1. 1. 1. `_`**## ## ## # ```**`_`

1. 1. 1. 1. `_`**## ## ## # When using OmniAuth in a Rails application you can add it to your middleware:**`_`

1. 1. 1. 1. `_`**## ## ## # ```ruby**`_`
1. 1. 1. 1. `_`**## ## ## # Rails.application.config.middleware.use OmniAuth::Builder do**`_`
1. 1. 1. 1. `_`**## ## ## #   require 'openid/store/filesystem' **`_`
1. 1. 1. 1. `_`**## ## ## #   provider :github, ENV['GITHUB_KEY'], ENV['GITHUB_SECRET']**`_`
1. 1. 1. 1. `_`**## ## ## #   provider :openid, store: OpenID::Store::Filesystem.new('/tmp')**`_`
1. 1. 1. 1. `_`**## ## ## # end**`_`
1. 1. 1. 1. `_`**## ## ## # ```**`_`

1. 1. 1. 1. `_`**## ## ## # By default, OmniAuth will configure the path `/auth/:provider`. It is created by OmniAuth automatically for you, and you will start the auth process by going to that path.**`_`

1. 1. 1. 1. `_`**## ## ## # Also by default, OmniAuth will return auth information to the path `/auth/:provider/callback` inside the Rack environment. In Sinatra, for example, a callback might look something like this:**`_`

1. 1. 1. 1. `_`**## ## ## # ```ruby**`_`
1. 1. 1. 1. `_`**## ## ## # # Support both GET and POST for callbacks**`_`
1. 1. 1. 1. `_`**## ## ## # %w(get post).each do |method|**`_`
1. 1. 1. 1. `_`**## ## ## #   send(method, "/auth/:provider/callback") do**`_`
1. 1. 1. 1. `_`**## ## ## #     env['omniauth.auth'] # => OmniAuth::AuthHash**`_`
1. 1. 1. 1. `_`**## ## ## #   end**`_`
1. 1. 1. 1. `_`**## ## ## # end**`_`
1. 1. 1. 1. `_`**## ## ## # ```**`_`

1. 1. 1. 1. `_`**## ## ## # Also of note, by default, if user authentication fails on the provider side, OmniAuth will catch the response and then redirect the request to the path `/auth/failure`, passing a corresponding error message in a parameter named `message`.  You may want to add an action to catch these cases.  Continuing with the previous Sinatra example, you could add an action like this:**`_`

1. 1. 1. 1. `_`**## ## ## # ```ruby**`_`
1. 1. 1. 1. `_`**## ## ## # get '/auth/fa## ## ## ## ## ## ## ## ## ## ## ilure' do**`_`
1. 1. 1. 1. `_`**## ## ## #   flash[:notice] = params[:message] # if using sinatra-flash or rack-flash**`_`
1. 1. 1. 1. `_`**## ## ## #   redirect '/'**`_`
1. 1. 1. 1. `_`**## ## ## # end**`_`
1. 1. 1. 1. `_`**## ## ## # ```**`_`

1. 1. 1. 1. `_`**## ## ## # ## In-Depth Documentation**`_`

1. 1. 1. 1. `_`**## ## ## # This wiki is the home for all official project documentation. Use the sidebar on the right to navigate to various documentation topics for more specific information.### ## **`_`