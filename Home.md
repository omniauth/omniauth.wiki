![OmniAuth Logo](http://img.skitch.com/20101004-gs9pa4nfui7kmsmfit7cf9akhs.png)

### OmniAuth 1.0

* [[OmniAuth 1.0]] - Learn about the upcoming release and how it differs from 0.3.
* [[List of Strategies]] - A list of OmniAuth 1.0 strategies that have been released. Community maintained.
* [[Frequently Asked Questions]] - Common questions about OmniAuth and answers for them.

### Resources

* [[Changelog]] - A list of the changes between versions of OmniAuth.
* [[Philosophy]] - An explanation of the philosophy behind OmniAuth.
* [[Roadmap]] - A plan for upcoming features for OmniAuth. 
* [Mailing List](http://groups.google.com/group/omniauth) - Google Group for questions and discussion of OmniAuth.
* [API Documentation](http://intridea.github.com/omniauth) - YARD-generated documentation for the OmniAuth code.
* [[FAQ]] - Check if someone resolved your problem already.
* [[Sites Using OmniAuth]] - A community-curated list of sites that are using OmniAuth for authentication.

### Documentation

* [[Auth Hash Schema]] - Learn what the contents of the auth hash returned by OmniAuth will include.
* [[Using Multiple Providers]] - The easiest way to use multiple providers from a single application.
* [[Contributing to OmniAuth]] - Some instructions for setting up an environment to contribute to OmniAuth.
* [[Integration Testing]] - OmniAuth has some facilities for easing integration testing. Learn about them here!
* [[Setup Phase]] - Information on the per-request setup phase.
* [[Dynamic Providers]] - How to modify the credentials of a provider at runtime.
* [[Saving User Location]] - Redirect users back to where they came upon login.
* [[Selectively loading Omniauth gems]] - e.g. if you're only using OAuth and don't want LDAP dependencies et al

### Provider-Specific Docs

* [[Developer Credentials List]] - Need to find out where to sign up for that consumer key and secret? Check here.
* [[LDAP|LDAP Authentication]]
* [[OpenID and Google Apps|OpenID and Google Apps]]

### Tutorials / Blog Posts
* [Detailed Tutorial for Rails 3 + Mongoid + Omniauth](https://github.com/railsapps/rails3-mongoid-omniauth) by Daniel Kehoe
* [Ruby on Rails CommunityGuides: Omniauth pure - Authentication with Facebook, Google, Google Apps, Twitter, Github, AOL, MyOpenID, ...](http://www.communityguides.eu/articles/16) [March 2011] with demo application on [Github](http://github.com/markusproske/omniauth_pure).
* [Separating Authentication and Identity with OmniAuth](http://bit.ly/aJqiGP) - Tutorial about integrating OmniAuth with Rails in a robust manner.
* [OmniAuth: Flexible, Unassuming Authentication](http://bit.ly/aLb4PL) - Announcement post, covers some philosophy behind OmniAuth and brief tech intro.
* [Railscasts: OmniAuth Screencast Part 1](http://railscasts.com/episodes/235-omniauth-part-1) and [Part 2](http://railscasts.com/episodes/236-omniauth-part-2) - A two-part video walkthrough of installing, configuring and using OmniAuth in existing Rails application.
* [Railscasts: Simple OmniAuth Screencast](http://railscasts.com/episodes/241-simple-omniauth) - A follow up screencast in the Railscasts series that demonstrates a simpler approach to using OmniAuth
* [An OmniAuth Provider for Everything Else](http://dira.ro/2010/11/30/omniauth-strategy-for-everything-else) - Great workup of how to write additional providers for OmniAuth.
* [Writing acceptance tests for OmniAuth](http://blog.plataformatec.com.br/2010/12/acceptance-tests-for-omniauth/) - A blog post with a tutorial explaining how to write an acceptance test for OmniAuth, including how to stub the Provider responses. 
* [Easy Rails OAuth integration testing with OmniAuth](http://blog.zerosum.org/2011/03/19/easy-rails-outh-integration-testing.html) - A blog post detailing how to test authentication workflow with Capybara
* [Dynamically Requesting Facebook Permissions with OmniAuth](http://www.mikepackdev.com/blog_posts/2-Dynamically-Requesting-Facebook-Permissions-with-OmniAuth) - Detailed explanation on dynamically setting Facebook permissions within the Setup Phase

### Examples
* [Completely Logout from Facebook](https://github.com/intridea/omniauth/wiki/Completely-Log-Out-From-Facebook) 
* [Using Omniauth with 2-Deep Wildcard Routes](http://stackoverflow.com/questions/5931439/rails-3-routing-constraint-and-regex/5931751#5931751)
* [Example app using Rails 3 + Mongoid + Omniauth](https://github.com/fortuity/rails3-mongoid-omniauth) by Daniel Kehoe
* [[Sinatra|Sinatra Example]] - A simple authentication example in Sinatra.
* Example Omniauth [Provider](https://github.com/joshsoftware/sso-devise-omniauth-provider) and [Client](https://github.com/joshsoftware/sso-devise-omniauth-client) including devise
