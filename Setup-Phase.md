The Setup Phase is a special Rack endpoint that can optionally be added to any OmniAuth strategy via the `:setup` option. It allows you to perform per-request setup on your provider for needs such as [[Dynamic Providers]].

### Invoking the Setup Phase

On any OmniAuth provider, you can set the `:setup` option to any of these values:

* `false` *(default)* - In this case, no per-request setup is performed by OmniAuth.
* `true` - When set to `true`, OmniAuth will call through to the setup endpoint on your app. By default, this is `/auth/:provider/setup`.
* **Rack App** - You can also set the `:setup` option to its own Rack endpoint (anything that responds to `call` and takes a single, hash environment argument). In this case your provided endpoint will be called before each phase instead of calling through to the application.

### Configuring the Setup Path

You can configure the setup path using the `:setup_path` option on your provider. It will also respond to any `:path_prefix` option set on the provider.

### Gotchas

I'm not sure how my team ended up doing this, but we added a `setup_phase` method in our custom strategy.  This is a ***very*** bad idea as it causes the setup_phase endpoint URL to be bypassed completely.  Morale of this story is: Do NOT add `def setup_phase` in your dynamic provider file unless you don't want to invoke the setup_phase endpoint. — [@stevenhaddox](https://github.com/stevenhaddox)