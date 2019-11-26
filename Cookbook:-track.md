In order to use `io.track` make sure that it is enabled:

```js
// activate the package
io.track.attach();
```

See [How to include](How-to-include) for more details. See [track](track) for the full documentation.

# Register an interest

We can register an interest in an I/O request without initiating it:

```js
// register for a value
io.get({
  url: '/url',
  wait: true
}).then(function (value) {
  console.log('Delayed value:', value);
});

// ...

// now we request it
io.get('/url').then(function (value) {
  console.log('Got value:', value);
});

// eventually it will print two lines:
// Delayed value: 42
// Got value: 42
```
