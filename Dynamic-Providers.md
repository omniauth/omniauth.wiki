# Dynamic Providers

In some cases you may run across the need to dynamically modify aspects
of a provider's strategy, such as the consumer key and secret or other
information. This will occur primarily in applications that allow users
to specify their own application's credentials. OmniAuth provides simple
facilities to accomplish just that.

Whenever a call is made to an OmniAuth endpoint (by default
this would be a path such as `/auth/twitter` or `/auth/twitter/callback`), 
OmniAuth will call through to a special setup phase if the `:setup` option
is set. You can learn more about the [[Setup Phase]] elsewhere.

Let's say we have a Rails application and want to dynamically change the
credentials for a Twitter provider based on the current user. First we
would add the setup option to our provider:

```ruby
Rails.application.config.middleware.use OmniAuth::Builder do
  provider :twitter, nil, nil, :setup => true
end
```

Next we add a route to our application to perform the setup:

```ruby
match '/auth/twitter/setup', :to => 'sessions#setup'
```

Next we would need a `SessionsController` (if you don't already have
one) with a `setup` action:

```ruby
class SessionsController < ApplicationController
  def setup
    # for OAuth strategies
    request.env['omniauth.strategy'].consumer_key = current_user.consumer_key
    request.env['omniauth.strategy'].consumer_secret = current_user.consumer_secret

    # the following works for OAuth2 strategies such as GitHub
    # request.env['omniauth.strategy'].client_id = current_user.consumer_key
    # request.env['omniauth.strategy'].client_secret = current_user.consumer_secret

    render :text => "Setup complete.", :status => 404
  end
end
```

So what we do here is modify the strategy's consumer key and secret from
the hash key in the environment, then we render a response with a `404`
status to let OmniAuth know that it should continue on with the
authentication flow.