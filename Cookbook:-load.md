Just including `io.load` activates it. See [How to include](How-to-include) for more details. See [load](load) for the full documentation.

# Include a JavaScript file

```js
io.load('/url').then(function () {
  console.log('Got it!');
});

io.load('/url', {q: 1}).then(function () {
  console.log('Got it!');
});

io.load('/url', {q: 2});
```
