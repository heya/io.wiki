`io.mock` mocks I/O requests by calling a client-based function, which decides what to return as a value for the request. It is indispensable for rapid application development, and for testing of any kind.

Don't forget to consult [the cookbook](./Cookbook:-mock) to see working snippets solving simple real-world problems.

# Logic

If `options` object has a Boolean property `mock`, it tells the `track` service to process or ignore a request. Otherwise, a default algorithm is used described in [Service](Service) documentation.

# `io.mock(url, callback)`

This procedure associates a callback with a URL.

The first parameter `url` can be:

* a string: if a URL ends with `'*'`, it assumes to be a prefix (without a star character), otherwise, an exact match is assumed.
* a regular expression: it runs with [test()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp/test) method. If it matches and `test()` returns `true`, its `callback` will be called and no more attempts to match a request will be made.
* a function: it is called with the same parameters as [Service](Service). If it returns a truthy value, its `callback` will be called and no more attempts to match a request will be made.

The second parameter `callback can be:

* a function that takes the same parameters as [Service](Service). It can return a full-blown XHR object &mdash; useful to simulate headers, and server errors &mdash; see `io.mock.makeXHR()` below for details, or a promise, or an actual value.
* a falsy value. In this case, the corresponding mock will be unregistered.

See the [Cookbook: mock](./Cookbook:-mock) for ideas.

# Exposed properties

## `io.mock.makeXHR(xhr)`

This function returns a simulated XHR object. It takes an object. Following properties are recognized:

* `status` &mdash; a server status. Default: `200`.
* `statusText` &mdash; a server status text as a string. Default: `'OK'`.
* `responseType` &mdash; an expected response type as a string. Default: `''`.
* `responseText` &mdash; a payload data as a string. Default: `''`.
* `headers` &mdash; a list of server headers as a string. Default: `''`.

See [XMLHttpRequest](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest) for details on each property.

## `io.mock.exact`

A dictionary object, which keys are exact URL strings to match.

## `io.mock.prefix`

A sorted array of objects with two properties:

* `url` &mdash; a URL prefix to match as a string.
* `callback` &mdash; a function to call, when we have a match.

Items are sorted in the reversed order or prefix length. Prefixes of the same length are sorted alphabetically.

## `io.mock.regexp`

An array of objects with two properties:

* `url` &mdash; a regular expression to match a URL.
* `callback` &mdash; a function to call, when we have a match.

Items are stored on a first-come-first-served basis. The first matching entry always wins. Attempts to add the same regular expression several times will replace the current `callback`.

## `io.mock.match`

An array of objects with two properties:

* `url` &mdash; a function to match a URL.
* `callback` &mdash; a function to call, when we have a match.

Items are stored on a first-come-first-served basis. The first matching entry always wins. Attempts to add the same regular expression several times will replace the current `callback`.

## Standard service properties

See [Service](Service) documentation for more details.

`io.mock` redefines a property `theDefault` setting it to `true`. It makes all I/O requests suitable for the service unless expressly prohibited by setting `options.mock` to `false`.