# How to include `heya-io`

`heya-io` can be installed with `npm` (newer versions instal packages using a flat structure) or `bower`. The former puts packages into `node_modules/`, the latter puts into `bower_components/`. In examples below we assume that `npm` was used.

## AMD

[AMD](http://requirejs.org/docs/whyamd.html) is the easiest option, because it takes care of all dependencies. Example (based on [tests.html](https://github.com/heya/io/blob/master/tests/tests.html)):

```html
<!DOCTYPE html>
<html>
  <head>
    <title>Example</title>
    <script>
      require.config({
        baseUrl: ".",
        packages: [
          {name: "heya-async", location: "node_modules/heya-async"},
          {name: "heya-io", location: "node_modules/heya-io"}
        ],
        paths: {
          domReady: "http://cdnjs.cloudflare.com/ajax/libs/require-domReady/2.0.1/domReady.min"
        }
      });
      require(["heya-io/io", "heya-async/FastDeferred", "domReady!"], function(io, Deferred){
        io.Deferred = Deferred; // use custom fast deferred
        // more code that use io()
      });
    </script>
  </head>
  <body>
    <!-- some HTML stuff -->
  </body>
</html>
```

The map of AMD modules:

| File name     | Returns    | Defines     | Description            |
| --------------|------------|-------------|------------------------|
| `io.js`       | `io`       |             | The main functionality |
| `jsonp.js`    | `jsonp`    |             | JSON-P transport       |
| `load.js`     | `load`     |             | `<script>` transport   |
| `mock.js`     | `io`       | `io.mock`   | Mock service.          |
| `track.js`    | `io`       | `io.track`  | Track service.         |
| `cache.js`    | `io`       | `io.cache`  | Cache service.         |
| `bundle.js`   | `io`       | `io.bundle` | Bundle service.        |
| `FauxXHR.js`  | `FauxXHR`  |             | Bundle service.        |
| `scaffold.js` | `scaffold` |             | Bundle service.        |
| `main.js`     | `io`       |             | Main + cache + bundle  |


## Globals

Using globals is easy too, but require to be careful with dependencies:

```html
<!DOCTYPE html>
<html>
  <head>
    <title>Example</title>
    <script src="node_modules/heya-async/dist/Micro.js"></script>
    <script src="node_modules/heya-async/dist/FastDeferred.js"></script>
    <script src="node_modules/heya-io/dist/io.js"></script>
    <script>
      heya.io.Deferred = heya.async.FastDeferred;
      // more code that use io()
    </script>
  </head>
  <body>
    <!-- some HTML stuff -->
  </body>
</html>
```

By default, `heya-io` uses `heya.io` global namespace. Mapping of files to globals:

| File name          | Global             | Description            |
| -------------------|--------------------|------------------------|
| `dist/io.js`       | `heya.io`          | The main functionality |
| `dist/jsonp.js`    | `heya.io.jsonp`    | JSON-P transport       |
| `dist/load.js`     | `heya.io.load`     | `<script>` transport   |
| `dist/mock.js`     | `heya.io.mock`     | Mock service.          |
| `dist/track.js`    | `heya.io.track`    | Track service.         |
| `dist/cache.js`    | `heya.io.cache`    | Cache service.         |
| `dist/bundle.js`   | `heya.io.bundle`   | Bundle service.        |
| `dist/FauxXHR.js`  | `heya.io.FauxXHR`  | Bundle service.        |
| `dist/scaffold.js` | `heya.io.scaffold` | Bundle service.        |
| `dist/main.js`     | `heya.io`          | Main + cache + bundle  |


### Dependencies

Implicitly `io` does not depend on any other package. Following internal dependencies are exist between files in `dist/`:

* `io.js` &mdash; no dependencies.
* `FauxXHR.js` &mdash; no dependencies.
* `scaffold.js` &mdash; no dependencies
* `jsonp.js` &mdash; `io.js`
* `load.js` &mdash; `io.js`
* `track.js` &mdash; `io.js`, `scaffold.js`
* `cache.js` &mdash; `io.js`, `scaffold.js`, `FauxXHR.js`
* `bundle.js` &mdash; `io.js`, `scaffold.js`, `track.js`, `FauxXHR.js`
* `mock.js` &mdash; `io.js`, `scaffold.js`, `FauxXHR.js`

# Make GET request

```js
io.get('/url').then(function (value) {
  console.log('got:', value);
});
```

# Make GET request with a query

```js
io.get('/url', {a: 1, b: 'x'}).then(function (value) {
  // GET /url?a=1&b=x
  console.log('got:', value);
});
```

# POST a form

Let's POST a form (may include files, or any other form elements):

```js
var formElement = document.querySelector('form');
heya.io.post('/form', new FormData(formElement));
```

# Use custom headers

```js
heya.io.get({
  url:     '/url',
  headers: {'Accept': 'application/xml', 'X-Token': 123}
}).then(function (value) {
  console.log('got:', value);
});
```

# Make various REST requests

```js

function done() { console.log('done'); }

io.post('/things', {name: 'Bob', age: 42}).then(done);
io.put('/things/5', {name: 'Alice', age: 33}).then(done);
io.patch('/things/7', {age: 14}).then(done);
io.remove('/things/3').then(done); 
```

# Check if a resource is present

```js
io.head('/url', {q: 1}).then(function () {
  console.log('present');
}).catch(function () {
  console.log('missing');
});
```

# Check for an error

```js
io.get('/url').then(function (value) {
  // do something with value
}).catch(function (value) {
  if (value instanceof io.BadStatus) {
    console.log('Bad server status:', value.xhr.status);
  } else if (value instance io.TimedOut) {
    console.log('I/O has timed out');
  } else if (value instance io.FailedIO) {
    console.log('Cannot initiate an I/O request');
  } else {
    console.log('Error:', value);
  }
});
```

# Check for headers

```js
io.get({
  url: '/url',
  returnXML: true
}).then(function (xhr) {
  console.log('Content-Type:', xhr.getResponseHeader('Content-Type'));
});
```

# Work with raw XHR result

```js
io.get({
  url: '/url',
  returnXML: true
}).then(function (xhr) {
  console.log('Status:', xhr.status, ' ', xhr.statusText);
  if (xhr.responseType === 'json') {
    console.log('JSON payload:', xhr.response);
  } else if (/^application\/json\b/.test(xhr.getResponseHeader('Content-Type'))) {
    console.log('JSON payload:', JSON.parse(xhr.responseText));
  }
});
```

# Run several requests sequentially

```js
io.get('/url', {q: 1}).then(function (value) {
  return io.get('/url', {q: value.id});
}).then(function (value) {
  return io.get('/url', {q: value.id});
}).then(function (value) {
  console.log('Final result:', value);
}).catch(function (value) {
  console.log('Error while executing:'. value.options);
});
```

# Run several requests in parallel

We will use [heya-async](https://github.com/heya/async):

```js
async.par(
  [io.get('/url', {q: 1}), io.get('/url', {q: 2})],
  io.Deferred // we will use the same deferred
).then(function (values) {
  values.forEach(function (value, index) {
    if (value instance io.FailedIO) {
      console.log('Request #' + index + ' has failed.');
    } else {
      console.log('Request #' + index ':', value);
    }
  });
});
```
