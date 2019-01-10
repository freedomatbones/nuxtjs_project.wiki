## Heroku
```
$ heroku config --app nuxtjs-project-01
=== nuxtjs-project-01 Config Vars
AUTH_AUTHORIZATION_ENDPOINT: https://oauth2-provider-01.herokuapp.com/oauth/authorize
AUTH_CLIENT_ID:              e908d9cf11484b4717207457e6ad49faf97388e7c3d9b6266ab088374757de3f
AUTH_CLIENT_SECRET:          9adf166dce2b72a13b2da0fd497641d97b52cc3d29e8c80ac486797602cde468
AUTH_REVOKE_ENDPOINT:        https://oauth2-provider-01.herokuapp.com/oauth/revoke
AUTH_USERINFO_ENDPOINT:      https://oauth2-provider-01.herokuapp.com/api/v1/me.json
HOST:                        0.0.0.0
NODE_ENV:                    production
NPM_CONFIG_PRODUCTION:       false
SIGN_OUT_ENDPOINT:           https://oauth2-provider-01.herokuapp.com/api/v1/users/sign_out.json

$ heroku config --app nuxtjs-project-02
=== nuxtjs-project-02 Config Vars
AUTH_AUTHORIZATION_ENDPOINT: https://oauth2-provider-01.herokuapp.com/oauth/authorize
AUTH_CLIENT_ID:              e0a04fc9eb9a59cc3f24e48e5f61ca1728301d42661b09fffc376b1e79d281e8
AUTH_CLIENT_SECRET:          fcef48ef0549d37f2f2843529bd91280b23342884e736c7c0a3a1d9120908d95
AUTH_REVOKE_ENDPOINT:        https://oauth2-provider-01.herokuapp.com/oauth/revoke
AUTH_USERINFO_ENDPOINT:      https://oauth2-provider-01.herokuapp.com/api/v1/me.json
HOST:                        0.0.0.0
NODE_ENV:                    production
NPM_CONFIG_PRODUCTION:       false
SIGN_OUT_ENDPOINT:           https://oauth2-provider-01.herokuapp.com/api/v1/users/sign_out.json
```

## Local
`.env`:
```
AUTH_AUTHORIZATION_ENDPOINT=http://localhost:3009/oauth/authorize
AUTH_REVOKE_ENDPOINT=http://localhost:3009/oauth/revoke
SIGN_OUT_ENDPOINT=http://localhost:3009/api/v1/users/sign_out
AUTH_USERINFO_ENDPOINT=http://localhost:3009/api/v1/me.json
AUTH_CLIENT_ID=1a4c798fffeb0fe63849a5ebc8fd6dcd416256f6228355ea09e5b6e8f280a7fc
AUTH_CLIENT_SECRET=63840f820feee26d4079e5bab79fc235654b88a1c11ee0745566d600c09008e6
```