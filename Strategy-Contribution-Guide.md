If you're building a new strategy for OmniAuth, there are a few things you'll probably want to know.

## OAuth Strategies

When building a new OAuth strategy, you **must** allow for an options hash as the last argument to the initializer. In order to make sure your strategy is conforming to expected behavior, a group of shared examples has been created. Create a spec for your strategy and populate it like so:

```ruby
    require 'spec_helper'
    
    # You MUST use the actual class, not a string of the class name here
    describe OmniAuth::Strategies::MyStrategy do
      it_should_behave_like 'an oauth strategy' # substitute 'oauth2' if writing an OAuth 2.0 strategy
    end
```