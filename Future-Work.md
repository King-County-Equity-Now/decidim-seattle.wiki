### Translations

As a proof of concept, we have added Seattle's tier 1 languages to the language
dropdown menu, (i.e. `available_locales` configuration). Decidim does not
support these languages out of the box and additional work will have to be done
to add translations. Reference [this documentation](https://docs.decidim.org/develop/en/advanced/managing_translations_i18n/)
to see the work involved to add full translations.

Because of a bug in the plans module, locales with a hyphen in the name, such
as `zh-Hans`, can't be trivially supported. The bug manifests as an error when
trying to edit plans in the admin interface. In the future, we should fix this
bug. For now, as of 7/21/20, we have worked around this bug by using
non-standard locale names `zhHans` (Chinese Simplified) and `zhHant` (Chinese
Traditional), without a hyphen. These are non-standard locale names. Update
the comment in `decidim.rb` when this issue is resolved.

### Social network authentication

Decidim supports single sign-on with [a variety of social providers](https://github.com/decidim/decidim/blob/master/docs/services/social_providers.md) out of the box. Seattle currently has Google, Facebook, and Twitter login enabled (as defined in `secrets.yml`).

The associated API keys for these services are stored in Heroku environment variables. 

#### Local testing

If you want to test SSO locally, you'll need to generate your own credentials. The [Decidim docs](https://github.com/decidim/decidim/blob/master/docs/services/social_providers.md) will walk you through the process of creating those.

Once generated, copy the correct ENV variable name from `secrets.yml` and place the API key in  `config/development_env.rb`. For example:

```
ENV["OMNIAUTH_FACEBOOK_APP_ID"] = 'key'
ENV["OMNIAUTH_FACEBOOK_APP_SECRET"] = 'secret'
```

Note: when creating Twitter OAuth credentials, make sure to list http://localhost:3000/users/auth/twitter/callback as a Callback URL.