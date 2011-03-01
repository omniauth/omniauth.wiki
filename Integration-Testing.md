**NOTE:** These features have not been released as of yet. They will be available for the `0.2.0` release of OmniAuth.

OmniAuth has some facilities for mocking its authentication flow when you are performing integration tests. Here's how it works.

## OmniAuth.config.test_mode

You can turn on "test mode" for OmniAuth like so:

    OmniAuth.config.test_mode = true

Once you have enabled test mode, all requests to OmniAuth will be short circuited to use the mock authentication hash as described below. A request to `/auth/provider` will redirect immediately to `/auth/provider/callback`.

## OmniAuth.config.mock_auth

The `mock_auth` configuration allows you to set per-provider (or default) authentication hashes to return during integration testing. You can set it like so:

    OmniAuth.config.mock_auth[:twitter] = {
      'uid' => '123545'
      # etc.
    }

You can set the `:default` key to return a hash for providers that haven't been specified. Once you set the mock auth hash and turn on test mode, all requests to OmniAuth will return an auth hash from the mock.

## OmniAuth.config.add_mock

You can also use the shortcut `#add_mock` method to quickly add a new mock provider. This information will automatically be merged with the default info so it will be a valid response.

```ruby
OmniAuth.config.add_mock(:twitter, {:uid => '12345'})
```

## Mocking Failure

If you set a provider's mock to a symbol instead of a hash, it will fail with that message.

```ruby
OmniAuth.config.mock_auth[:twitter] = :invalid_credentials
```