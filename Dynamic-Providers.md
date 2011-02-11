# Dynamic Providers

In some cases you may run across the need to dynamically modify aspects
of a provider's strategy, such as the consumer key and secret or other
information. This will occur primarily in applications that allow users
to specify their own application's credentials. OmniAuth provides simple
facilities to accomplish just that.

Whenever a call is made to an OmniAuth request phase path (by default
this would be a path such as `/auth/twitter`), OmniAuth will call
through to the underlying application before proceeding. It also sets
the detected strategy to the environment key `omniauth.strategy`. Using
this information, you can easily modify the strategy's properties at
runtime.

Let's say we have a Rails application and want to dynamically change the
credentials for a Twitter provider based on the current user. First we
would add a route:

    match '/auth/twitter', :to => 'sessions#setup'

Next we would need a `SessionsController` (if you don't already have
one) with a `setup` action:

    class SessionsController < ApplicationController
      def setup
        request.env['omniauth.strategy'].consumer_key =
current_user.consumer_key
        request.env['omniauth.strategy'].consumer_secret =
current_user.consumer_secret
        render :text => "Setup complete.", :status => 404
      end
    end

So what we do here is modify the strategy's consumer key and secret from
the hash key in the environment, then we render a response with a `404`
status to let OmniAuth know that it should continue on with the
authentication flow.

**Responding with a status other than 404 will make OmniAuth assume that
you want to return the app's response instead and will stop the OmniAuth
flow.**
