Just including `io.jsonp` activates it. See [How to include](How-to-include) for more details. See [jsonp](jsonp) for the full documentation.

# Make a JSON-P call

```js
io.jsonp('/url').then(function (value) {
  console.log('Got:', value);
});

io.jsonp('/url', {q: 1}).then(function (value) {
  console.log('Got:', value);
});
```

# Change a callback name

```js
io.jsonp({
  url: '/url',
  callback: 'cb' // new callback name
}).then(function (value) {
  console.log('Got:', value);
});
```