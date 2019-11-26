# I/O

`io` is used on browser to communicate with servers. It is a thin wrapper over
[XMLHttpRequest](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest) AKA **XHR**, and [fetch()](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API),
based on promises (special fast implementation of promises is provided with [heya-async](https://github.com/heya/async)).
With its modular design it can use other transports ([JSON-P](http://json-p.org/) and `<script>` come included), and I/O orchestration services (an application-level cache, a `bundle` service, and track for I/O requests), as well as flexible I/O mocking facilities.

It has three main purposes:

1. Provide a convenient flexible helper to code I/O requests.
2. Provide a way to customize an I/O handling to account for peculiarities of a given server environment including URL rewriting, handling custom error envelopes, implementing application-specific retries, and so on.
3. Provide a solid foundation to orchestrate I/O (see [bundle](bundle)).

As such the following simple API is provided:

* `io.get()` &mdash; GET a resource.
* `io.post()` &mdash; make a POST call.
* `io.put()` &mdash; make a PUT call.
* `io.patch()` &mdash; make a PATCH call.
* `io.remove()`, `io.del()`  and `io['delete']()` &mdash; make a DELETE call.
* `io.head()` &mdash; make a HEAD call.
* `io.options()` &mdash; make an OPTIONS call.

All of them are built on top of:

* `io()` &mdash; make any call using XHR.

`io` exposes various parameters to customize its behavior including join points suitable for [AOP](https://en.wikipedia.org/wiki/Aspect-oriented_programming) and functional replacement techniques.

See the [main API](Main-API), and [How to include](How-to-include) for more details.

The following [services](Services) come bundled with `io` and work transparently with the above API:

* [bundle](bundle) &mdash; bundles several calls together, sends them as a bundle, perform I/O locally on a server, which sends the results back, unbundles them, and returns transparently to subscribers.
  * [Why bundle?](Why-bundle%3F) &mdash; the answers!
* [cache](cache) &mdash; an application-level flexible cache, which is completely controlled by an application.
* [track](track) &mdash; tracks I/O reusing duplicated requests, waiting for a request in flight, instead of issuing another request, and so on.
* [mock](mock) &mdash; allows to intercept and process I/O requests on a client by returning constants or calculated values, redirecting, and so on. A must for writing tests!
* [bust](bust) &mdash; helps to generate a randomized query value to bust browser's cache.
* [retry](retry) &mdash; retries unreliable services.

Following simple transports are there as well:

* [jsonp](jsonp) &mdash; make a JSON-P call.
* [load](load) &mdash; include a Javascript with `<script>`.
* [fetch](fetch) &mdash; use `fetch()` to handle HTTP calls.

Useful utilities:

* [url](url) &mdash; forms a URL, while sanitizing parameters.

Don't forget to check out code snippets in the cookbooks:

* [Cookbook: main](./Cookbook:-main)
  * [Cookbook: manipulate requests](./Cookbook:-manipulate-requests)
  * [Cookbook: manipulate responses](./Cookbook:-manipulate-responses)
* Services:
  * [Cookbook: bundle](./Cookbook:-bundle)
  * [Cookbook: cache](./Cookbook:-cache)
  * [Cookbook: mock](./Cookbook:-mock)
  * [Cookbook: track](./Cookbook:-track)
  * [Cookbook: bust](./Cookbook:-bust)
  * [Cookbook: retry](./Cookbook:-retry)
* Transports:
  * [Cookbook: jsonp](./Cookbook:-jsonp)
  * [Cookbook: load](./Cookbook:-load)
  * [Cookbook: fetch](./Cookbook:-fetch)
