OmniAuth comes with a middleware to easily combine multiple strategies on a single application. It works like so:

    use OmniAuth::Builder do
      provider :twitter, 'CONSUMER_KEY', 'CONSUMER_SECRET'
      provider :open_id, OpenID::Store::Filesystem.new('/tmp')
    end

You may specify a class instead of a symbol to integrate custom strategies.

An example of specifying OpenID service providers would look like:

    use OmniAuth::Builder do
      provider :open_id, OpenID::Store::Filesystem.new('/tmp'), {:name => "google", :domain => "https://www.google.com/accounts/o8/id" }
      provider :open_id, OpenID::Store::Filesystem.new('/tmp'), {:name => "yahoo", :domain => "https://me.yahoo.com"}
      ...
    end