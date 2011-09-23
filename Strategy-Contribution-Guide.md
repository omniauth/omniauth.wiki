**Note:** This document is now aimed at OmniAuth 1.0 and as such should not be assumed to be accurate for versions 0.3 and prior.

## So you want to build an OmniAuth strategy...

Awesome! It's actually really quite easy to do, but can be a daunting task for people who aren't as familiar with the OmniAuth code. We're going to step through the creation of a basic strategy that will cover most of the parts of the OmniAuth core classes and help you understand the authentication lifecycle as well as all of the little conveniences that OmniAuth has to offer.

Our goal will be to walk through the construction of the `Developer` strategy included with OmniAuth as both an example and a handy tool for times when you might want to worry about the real-world strategies "later." The developer strategy is essentially a "fake" strategy, one that simply pipes user input straight back out the other side to create "users" that have no database or external service backing them up. This is obviously something that should **never** be used in a production environment, but serves as a useful kickstart if your authentication has some complexities that you'd rather not deal with at the outset.

## Creating a Strategy

All OmniAuth strategies are simply Ruby classes that include the `OmniAuth::Strategy` mixin module. This is a heavyweight module that adds quite a bit of functionality to your class, so while it is **possible** to use this on an existing class, the common use case will be including it in a bare class (think of it as being similar to MongoMapper, DataMapper and other include-based ORMs).

So for our developer strategy, that's how we'll start: by defining the class and including the proper module. If we define our class in the `OmniAuth::Strategies` namespace that will allow it to be declared by symbolic name instead of class in an `OmniAuth::Builder` call (more on that later). So let's get started:

```ruby
require 'omniauth'

module OmniAuth
  module Strategies
    class Developer
      include OmniAuth::Strategy
    end
  end
end
```