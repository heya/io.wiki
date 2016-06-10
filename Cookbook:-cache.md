In order to use `io.cache` make sure that it is enabled:

```js
// set custom properties (can be done at any time)
io.cache.storage = io.cache.makeStorage('localStorage');
// defaults are sane, so you are unlikely to modify anything

// activate the package
io.cache.attach();
```

See [How to include](How-to-include) for more details.
