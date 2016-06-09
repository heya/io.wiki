Just including `io.load` activates it.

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
