# `io.bundle`

In order to use `io.bundle` make sure that following files are included in the following order:

* `io.js`
* `FauxXHR.js`
* `bundle.js`

After that `io.bundle` should be enabled:

```js
// set custom properties (can be done at any time)
io.bundle.waitTime = 30; // ms
io.bundle.url = '/custom/bundle'; // URL for a bundler

// activate the package
io.bundle.attach();
```

## Time-based bundling

By default bundles are formed within 20ms window. That's probably enough to capture all I/O requests issued on a current execution thread,
and even requests that delayed by DOM layout events. Just enable `io.bundle`, and it should start working.

```js
io.bundle.attach();
// ...

// now we can collect requests

// ...
io.get(url1).then(/* ... */).done(/* ... */);

// ...
io.get(url2).done(/* ... */);

// ...
io.get(url3).done(/* ... */);

// all three requests will be sent as one bundle
```

## Explicit bundling

If we know when we issue requests, we can opt in for an explicit collecting of bundles:

```js
io.bundle.waitTime = 0; // turn off a time-based bundle collection
io.bundle.attach();
// ...

// now we can collect requests

io.bundle.start();  // start collecting a bundle
initStuff();              // this procedure can issue I/O requests
io.bundle.commit(); // stop collecting and send out a bundle
```

If we actually know what requests we want to issue, we can make it even easier:

```js
io.bundle.waitTime = 0; // turn off a time-based bundle collection
io.bundle.attach();
// ...

io.bundle.submit([url1, url2, url3]);
```

## `heya-defer`-based bundling

Time-based bundling introduces a necessary delay, when a bundle is collected. If we want to reduce it as much as possible,
and we are fine with collecting requests only from a current execution thread, we may use [heya-defer](https://github.com/heya/defer) for that:

```js
io.bundle.waitTime = 0; // turn off a time-based bundle collection

// let's attach our alternative bundling mechanism to inspect()
var oldInspect = io.bundle.inspect;
io.bundle.inspect = function (options) {
  var promise = oldInspect(options);
  if (promise) {
    return promise;
  }
  if (!io.bundle.isStarted()) {
    io.bundle.start();
    defer.asap(function () {
      io.bundle.commit();
    });
  }
  return null;
};

io.bundle.attach();
// ...

// now we can collect requests

// ...
io.get(url1).then(/* ... */).done(/* ... */);

// ...
io.get(url2).done(/* ... */);

// ...
io.get(url3).done(/* ... */);

// all three requests will be sent as one bundle
```

## Pre-fetching

We can issue a bundle request before actually loading any JavaScript library. This way we shifted a data acquisition way forward, so our code will wait less, or, potentially, data will be ready by the time we can consume it.

```html
<!doctype html>
<html>
  <head>
    <!-- meta information goes here -->
    <script>
      'use strict';
      // data ahead section
      (function () {
        // put forward a bundle
        var xhr = new XMLHttpRequest();
        xhr.onload = function () {
          var data = JSON.parse(xhr.responseText);
          if (window.heya && heya.io && heya.io.bundle) {
            // if io.bundle is ready, use it to unbundle
            heya.io.bundle.unbundle(data);
          } else {
            // otherwise store it for future unbundling
            window.__io_initial_bundle = data;
          }
          // no need to fly() the requests => they are already in the cache
          delete window.__io_initial_options;
        };
        // send out a bundle saving original options (URLs) to fly() later
        xhr.open('PUT', '/bundle', true);
        window.__io_initial_options = ['/me', '/menu', '/clients'];
        xhr.send(JSON.stringify(window.__io_initial_options));
      }());
    </script>
    <script src="our.js"></script>
    <!-- other import, like CSS styles goes here -->
  </head>
  <body>
    <!-- HTML goes here -->
  </body>
</html>
```

The first script session is short. It issues a request for a bundle, which will be collected in `our.js` file.
We assume that it includes all code we need for our web application. We may import more JavaScript files before `our.js`.

Somewhere in `our.js` but after `bundle.js` is loaded we may deal with our pre-fetch:

```js
// somewhere in our.js after bundle.js,
// but preferably before our actual app code

(function () {
  'use strict';
  io.bundle.attach();

  // processing an initial bundle
  if (window.__io_initial_options) {
    // register I/O requests in progress
    io.bundle.fly(window.__io_initial_options);
    delete window.__io_initial_options;
    // if we don't fly() them, they can be reinitiated
    // by our code that requests those resources
  }
  if (window.__io_initial_bundle) {
    // if data have arrived => unbundle it
    io.bundle.unbundle(window.__io_initial_bundle);
    delete window.__io_initial_bundle;
  }
}());
```

## Pre-fetching with a custom endpoint

We may create a custom endpoint, which will return a custom bundle with mosts responses required in the future.
Frequently, such endpoint takes no direct arguments figuring out details from a session object.

The code will be similar to the previous pre-fetch case.

```html
<!doctype html>
<html>
  <head>
    <!-- meta information goes here -->
    <script>
      'use strict';
      // data ahead section
      (function () {
        // put forward a bundle
        var xhr = new XMLHttpRequest();
        xhr.onload = function () {
          var data = JSON.parse(xhr.responseText);
          if (window.heya && heya.io && heya.io.bundle) {
            // if io.bundle is ready, use it to unbundle
            io.bundle.unbundle(data);
          } else {
            // otherwise store it for future unbundling
            window.__io_initial_bundle = data;
          }
          // no need to fly() the requests => they are already in the cache
          delete window.__io_initial_options;
        };
        // send out a bundle saving original options (URLs) to fly() later
        xhr.open('GET', '/custom/endpoint', true);
        window.__io_initial_options = ['/me', '/menu', '/clients'];
        xhr.send(null);
      }());
    </script>
    <script src="our.js"></script>
    <!-- other import, like CSS styles goes here -->
  </head>
  <body>
    <!-- HTML goes here -->
  </body>
</html>
```

As you can see the code is quite similar, but we use GET without any payload. We still need to register options (URLs) our code may to issue immediately.

The code snippet in `our.js` will be the same.
