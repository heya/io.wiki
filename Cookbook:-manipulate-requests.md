This is part of the main module.

# "Virtual" hosts

```js
const redirects = {
  $api: window.API_HOST,
  $assets: window.ASSETS_HOST,
  $auth: window.AUTH_HOST
};
const redirectSources = Object.keys(redirects);

const prevProcessOptions = heya.io.processOptions;
heya.io.processOptions = options => {
  options = prevProcessOptions(options);

  for (let i = 0; i < redirectSources.length; ++i) {
    const redirect = redirectSources[i];
    if (redirect.length && options.url.substr(0, redirect.length) === redirect &&
        options.url.charAt(redirect.length) === '/') {
      const newOptions = Object.create(options);
      newOptions.url = redirects[redirect] + newOptions.url.substr(redirect.length);
      return newOptions;
    }
  }

  return options;
};
```

Now we can access our hosts without thinking about their actual names (e.g., in different environments):

```js
const thing = await heya.io.get('$api/things/1');
await heya.io.patch(`$assets/${thing.assetId}`, {text: 'a toy'});
heya.io.cache.remove('$auth/*');
```

# Add authentication headers