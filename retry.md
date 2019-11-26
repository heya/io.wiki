`io.retry` retries unreliable services. Obviously this feature should be used with great care.

Don't forget to consult [the cookbook](./Cookbook:-retry) to see working snippets solving simple real-world problems.

# Logic

A request is processed only if it explicitly registered: `options` object should have an integer property `retries`.

If `options.retries` is positive, it limits how many times we can retry an external server. Additionally, we can specify a function property `continueRetries()`, which can terminate retries earlier by returning `false`. If it returns `true` and `retries` are not exhausted yet, the service will continue repeating calls.

If `options.retries` is non-positive (zero or negative) retries are driven solely by `continueRetries()` &mdash; requests will continue until it returns `false`.

Every retry is subject to delay, which can be controlled externally. See below for more details.

## `options.continueRetries(xhr, retry, options)`

The function takes three parameters:

* `xhr` &mdash; an [XHR](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest) object returned from a transport. It can be inspected to terminate retries. For example, `xhr.status` can be used to inspect the returned status code.
* `retry` &mdash; an integer starting with 1 to number retries.
* `options` &mdash; the options object used to initiate this request.

The function should return a truthy value to continue iterations, and a falsy value to terminate them and return whatever we have at this moment.

The default implementation returns a truthy value for all non-2XX status codes continuing retries and returns a truthy value otherwise.

# Exposed properties

Like any service, `io.retry` works transparently with `io`, but it exposes some helpers.

## `io.retry.delay(ms)`

This function returns a promise, which is resolved after `ms` milliseconds.

This function is exposed mostly for reuse and is not meant to be overridden.

## `io.retry.initDelay`

This variable can take integer values, which specify a delay in milliseconds for the first retry. The default: 50.

## `io.retry.nextDelay(delay, retry, options)`

This function takes three parameters:

* `delay` &mdash; an integer value for a previous delay in milliseconds. The very first call will have a value of `io.retry.initDelay`.
* `retry` &mdash; the same as in `options.continueRetries()` described above.
* `options` &mdash; the same as in `options.continueRetries()` described above.

The returned value is an integer number of milliseconds to use to delay this retry.

The default implementation returns `delay` unchanged, but by overriding this function it is possible to implement more complex retry algorithms like the [exponential backoff](https://docs.aws.amazon.com/general/latest/gr/api-retries.html).

## Standard service properties

See [Service](Service) documentation for more details.

