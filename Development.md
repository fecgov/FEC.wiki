## Feature flags

The idea behind feature flags is that new features can be enabled/disabled per environment with a simple configuration change.

Some of the FEC projects are using feature flags which work similarly. In general, they work with an environment variable or [user provided credential](http://docs.cloudfoundry.org/devguide/services/user-provided.html) (on Cloud Foundry). This is parsed and made available as a `FEATURES` dictionary with boolean fields describing whether the feature is active or not.


### Using features locally

settings.py includes a set of `FEATURES` which can be enabled using environment flags or via `settings.local`.

```
# settings/local.py
FEATURES['legal'] = 1
```

or at runtime

```
FEC_FEATURE_LEGAL=1 python manage.py runserver
```


### Enabling/disabling features on Cloud Foundry

The feature flags are provided by the [credential service](http://cli.cloudfoundry.org/en-US/cf/update-user-provided-service.html). `cf` will prompt for the value.

```
cf update-user-provided-service fec-creds-dev -p FEC_FEATURE_LEGAL

FEC_FEATURE_LEGAL> 1
Updating user provided service fec-creds-dev in org fec / space dev as aaron.borden@gsa.gov...
OK
TIP: Use 'cf restage' for any bound apps to ensure your env variable changes take effect
```

Then, you can `restage` the app or re-deploy without downtime via `cf zero-downtime-push app -f manifest.yml`.

To **disable** a feature, be sure it set it to the empty string or remove it from the credential service entirely. `"0"` will actually evaluate to `True`.


### Disclaimer

Feature flags introduce complexity to your app because there is additional code that runs conditionally when the feature is enabled. This can make code difficult to read, as you may have to check the environment configuration to determine if certain code paths are executing or not.

- Don't combine feature flags
- Avoid checking the feature flag in multiple places, the fewer the better.
- The code that runs under the feature flag should be as simple as possible e.g. adding a CSS class or hiding/showing a link to a new page or functionality
- Remove and clean up the feature flag ASAP