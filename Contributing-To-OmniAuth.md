If you would like to contribute to OmniAuth, here's the process you should follow:

1. Fork the project.
2. Make your fixes/changes.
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