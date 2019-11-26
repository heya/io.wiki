In order to use `io.fetch` make sure that it is enabled:

```js
// activate the package
io.fetch.attach();

// deactivate the package
io.fetch.detach();
```

See [How to include](How-to-include) for more details. See [fetch](fetch) for the full documentation.

# Set fetch defaults

```js
io.get({
  url: '/url',
  fetchMode: 'no-cors',
  fetchCredentials: 'omit',
  fetchReferrerPolicy: ''
}).then(function (value) {
  console.log('Got:', value);
});
```
