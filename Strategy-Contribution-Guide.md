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

## The Authentication Lifecycle

OmniAuth strategies can essentially be broken into a number of "phases" that happen sequentially to authenticate a user and garner any necessary information. These steps are:

1. **The Setup Phase:** This optional phase allows developers to configure a strategy dynamically at runtime.
   You should never assume when creating a strategy that it will be static (i.e. don't use class variables or   
   other mechanisms that can't be safely changed on a request-to-request basis). Luckily, you don't need to do
   anything to enable this phase since OmniAuth takes care of it for you.
2. **The Request Phase:** This can be considered an "information gathering" phase where the end user is asked 
   to provide information or redirected to an external site to authenticate. You will be implementing this 
   phase by overriding the `request_phase` method in the strategy (we'll cover that in the next section).
3. **The Callback Phase:** This phase is used to take the information gathered in the request phase, transform 
   it into the standardized schema required by OmniAuth, and then present it back to the underlying 
   application. OmniAuth has some convenience methods to help this phase go as smoothly as possible.

And that's it! Every strategy must have a request and callback phase to function properly, and the setup phase is taken care of automatically, so you really only have two things to worry about when constructing your strategy. Lucky you!

## Defining the Request Phase

### OmniAuth::Form

## Defining the Callback Phase

### Working With The AuthHash

### Fetching External Data