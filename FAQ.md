# FAQ

## How to fix OAuth::Unauthorized error for Twitter provider?

You need to set Callback URL in Twitter settings. Example configuration for development environment can look like:

```
http://127.0.0.1:3000/auth/twitter/callback
```