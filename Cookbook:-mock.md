In order to use `io.mock` make sure that it is enabled:

```js
// activate the package
io.mock.attach();
```

See [How to include](How-to-include) for more details. See [mock](mock) for the full documentation.

# Return a constant value

```js
io.mock('/url', function () {
  return 42;
});

// ...

io.get('/url').then(function (value) {
  console.log('Got:', value);
});
// prints: Got: 42
```

# Redirect

```js
io.mock('/a', function () {
  return io.get('/b');
});
```

# Catch requests by an exact URL

```js 
io.mock('/url', function () {
  // return something
});

// ...

io.get('/url').then(function (value) {
  // gets our mocked value
});

io.get('/url/a').then(function (value) {
  // unmocked request
});
```

# Catch requests by a prefix

```js 
io.mock('/url*', function () {
  // return something
});

// ...

io.get('/url').then(function (value) {
  // gets our mocked value
});

io.get('/url/a').then(function (value) {
  // gets our mocked value
});
```

# Catch requests by a regular expression

```js 
io.mock(/^\/url/, function () {
  // return something
});

// ...

io.get('/url').then(function (value) {
  // gets our mocked value
});

io.get('/url/a').then(function (value) {
  // gets our mocked value
});
```

# Catch requests by a matcher function

```js
const matcher = options =>
  options.method !== 'GET' &&
  /\/url\//i.test(options.url);

io.mock(matcher, function () {
  // return something
});

// ...

io.get('/url').then(function (value) {
  // gets our mocked value
});

io.get('/url/a').then(function (value) {
  // gets our mocked value
});
```

# Remove a mock

In this example, we will removed mocks set up earlier:

```js
io.mock('/url');
io.mock('/url*');
io.mock(/^\/url/);
io.mock(matcher);
```

# Introduce delay

We use [timeout](https://github.com/heya/async/wiki/async.timeout) of [heya-async](https://github.com/heya/async):

```js
io.mock('/url', function () {
  return timeout.resolve(500, io.Deferred).then(function () {
    return 42;
  });
});
```

# Cascade calls

```js
io.mock('/url', function () {
  return io.get('/a').then(function (value) {
    return io.get('/b', {q: value.id});
  });
});
```

# Simulate a server error

```js
io.mock('/url', function () {
  return io.mock.makeXHR({
    status: 500
  });
});
```
