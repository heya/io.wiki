In order to use `io.cache` make sure that it is enabled:

```js
// optional:
// set custom properties (can be done at any time)
io.cache.storage = io.cache.makeStorage('localStorage');
// defaults are sane, so you are unlikely to modify anything

// activate the package
io.cache.attach();
```

See [How to include](How-to-include) for more details.

# Opt out from caching

By default all GET requests will be cached. How to opt out?

```js
var req = io.get({
  url: 'abc',
  cache: false
});
// not cached
```