OmniAuth is in the process of shedding its minor versions and heading for 1.0. However, along with this upcoming major release will be a complete re-evaluation of everything OmniAuth does from the ground up. This wiki page is a central hub for an ongoing description of what those changes will be.

## Separate Gems

The largest change in OmniAuth 1.0 is that OmniAuth will no longer adopt a centralized model for its strategies. Until now, if you had the `omniauth` gem you had access to 50+ strategies that were maintained in the central OmniAuth repository. As the project has grown this has become a maintenance problem and so, with 1.0, we are jettisoning the old model and adopting a new, one-gem-per-provider model.

What this means is that if I want my application to have Facebook, Twitter, and GitHub authentication, where once I did this:

```ruby
gem 'omniauth'
```

I will now need to do this:

```ruby
gem 'omniauth-twitter'
gem 'omniauth-facebook'
gem 'omniauth-github'
```

Note that in addition to the new requirement to add each strategy individually, the gems are now named `omniauth-strategyname` instead of the existing `oa-strategyname`. While it means typing a few more characters, I believe this will make things less confusing going forward.

Other than needing to require the gems separately, OmniAuth will otherwise work pretty much the way it does now from the using developer's perspective. Users will still be able to use `OmniAuth::Builder` to make multiple strategies accessible and so on.