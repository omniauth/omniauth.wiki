*This is a documentation stub and should be expanded. Feel free to help make it more robust!*

The setup phase exists to allow for request-time modification of an OmniAuth strategy. Here's how you might use it:

    SETUP_PROC = lambda do |env| 
      request = Rack::Request.new(env)
      user = User.find_by_subdomain(request.subdomain)
      env['omniauth.strategy'].options[:consumer_key] = user.consumer_key
      env['omniauth.strategy'].options[:consumer_secret] = user.consumer_secret
    end
    
    use OmniAuth::Builder.new do
      provider :twitter, :setup => SETUP_PROC
    end

As you can see, you can pass a Proc (or anything that responds to `call`) to the `:setup` option when you specify a strategy and it will be called before the request and callback phases. Here you will have access to the running strategy via `env['omniauth.strategy']` and you can modify it how you like.