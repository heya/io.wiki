`io.cache` provides an application-level cache, so a client-side code may control and clear cache depending on application logic.

# Logic

If `options` object has a Boolean property `cache`, it tells the cache service to process or ignore a request. Otherwise a default algorithm is used described in [Service](Service) documentation.

If `options` object has a property `bust` (see [bust](bust)), and it is truthy, it ignores the value of `cache` assuming that this request should not be cached.

When `cache` retrieves an information, it constructs a fake XHR object, which mimics the real `XMLHttpRequest`. In most cases there is no difference for an application which one is used.

# Exposed properties

As any service, `io.cache` works transparently with `io`, but it exposes some helpers.

## `io.cache.save(options, result)`

This function stores a result for an I/O request described by `options`. The `result` object can be:

* An instance of `io.Result`. In this case its `xhr` property is used to store all pertinent details.
* A JSON-compatible object or value.

## `io.cache.remove(options)`

This function removes a cached object, which corresponds to `options`.

*(As of 1.3.0)* If `options` is a string, which ends with `'*'`, it is assumed to be a wildcard and all cached resources with a URL prefixed by `options` (sans `'*'`). For example, `'/abc*'` will delete cached resources for `'/abc'`, `'/abc?q=x'`, `'/abc/xyz'`, and `'/abcd'`.

*(As of 1.3.0)* If `options` is a regular expression object, it will be applied to all cached resources, which URL satisfies the regular expression. For example, `/^https/` will delete all cached resources starting with `'https'` like `'https:/example.com/'`, but not `'/https'` nor `'/abc?q=https'`.

## `io.cache.saveByKey(key, result)`

This function is similar to `io.cache.save()`, but uses a unique key instead of `options`. It is used to implement `io.cache.save()`, and exposed mostly for efficiency.

## `io.cache.storage`

This is a cache object, which is used to store and retrieve cached data. It has following properties:

* `store(key, data)` &mdash; stores data using a unique string key. Data is assumed to be a JSON-compatible object or value.
* `retrieve(key)` &mdash; returns data by its string key, or `undefined`, if not found.
* `remove(key)` &mdash; deletes data by its string key.
* `clear()` &mdash; deletes all data in the cache.

An application rarely, if ever, needs to use `io.cache.storage` directly. But it can assign this object to implement custom caches.

## `io.cache.makeStorage(type)`

This function creates a cache storage object, which can be assigned to `io.cache.storage` directly. `type` should be a string. Two values are valid:

* `'sessionStorage'` &mdash; create a cache based on [sessionStorage](https://developer.mozilla.org/en-US/docs/Web/API/Window/sessionStorage).
* `'localStorage'` &mdash; create a cache based on [localStorage](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage).

This is a helper function, which is used internally.

## Standard service properties

See [Service](Service) documentation for more details.

