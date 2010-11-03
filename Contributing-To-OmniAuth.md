If you would like to contribute to OmniAuth, here's the process you should follow:

1. Fork the project.
2. Make your fixes/changes. [Document them](#h_documentation) nicely.
3. Do **not** change gem version numbers.
4. If adding a provider, add it to the list in README.markdown.
5. Submit your pull request as an issue to the official repository. We'll get to it as soon as we can.

## Development Environment

### RVM

Setup an `.rvmrc`

    rvm gemset use omniauth

If you have not set the create flag, you will need to create the gemset manually.

### Bootstrap gems

You need the `bundler` and `term-ansicolor` gems to get started

    gem install bundler
    gem install term-ansicolor

### Install all dependencies

There is a rake task that loads all the required gems

    rake dependencies:install

### Run the tests

If all is well, you should have a green run

    rake spec

### Start writing code!

If you are creating a new strategy, please take a look at the [[Strategy Contribution Guide]] for more information about specific requirements.

<h2 id='h_documentation'>Documentation</h2>

OmniAuth utilizes [YARD](http://yardoc.org) for documentation generation with Markdown as the documentation format. When contributing, please keep this in mind when writing any documentation. You can generate the documentation for all of OmniAuth by running `rake doc` in the root directory. Note: you must have the YARD gem installed for this to work. Documentation is generated for each new version and [published to GitHub pages](http://intridea.github.com/omniauth).