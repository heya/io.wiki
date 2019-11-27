In order to use `io.retry` make sure that it is enabled:

```js
// optional:
// set custom properties (can be done at any time)
io.retry.initDelay = 100; // ms (the default: 50)
// defaults are sane, so you are unlikely to break anything

// activate the package
io.retry.attach();
```

See [How to include](How-to-include) for more details. See [retry](retry) for the full documentation.

# Retry any failures

The snippet below will retry all failed requests up to 5 times:

```js
const req = io.get({
  url: '/abc',
  retries: 5
});
```

# Retry 5XX

The snippet below will retry all requests failed with 5XX up to 3 times:

```js
const req = io.get({
  url: '/abc',
  retries: 3,
  continueRetries: result => result.xhr.status >= 500
});
```

# Retry 502, 503, 504 without limits

Imagine that our server is being updated and while it restarts a deployment system returns 502 (bad gateway), 503 (service unavailable), or 504 (gateway timeout). We want to skip those codes retrying until our service returns something useful, like 500:

```js
const req = io.get({
  url: '/abc',
  retries: 0, // important!
  continueRetries: result => result.xhr.status >= 502 && result.xhr.status <= 504
});
```

# Implement polling

Imagine that we start some asynchronous process which we want to poll at some endpoint. That endpoint takes a process id and returns 204 if the process is still running or 200 with a payload which describes how it has finished:

```js
const req = io.get({
  url: '/status',
  query: {pId: 12345},
  retries: 0, // no limit
  continueRetries: result => result.xhr.status == 204
});
```

# Exponential backoff and jitter retries

Let's implement [exponential backoff and jitter](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/) recommended by AWS:

```js
const CAP = 5000; // Delays should be less than 5 seconds

io.retry.initDelay = 10; // we start with 10 milliseconds
io.retry.nextDelay = delay => {
  const jitter = delay * Math.random();
  return Math.min(CAP, delay + jitter);
};
```

The same algorithm implemented for a specific request:

```js
const req = io.get({
  url: '/abc',
  retries: 3,
  initDelay: 10,
  nextDelay(delay) {
    const jitter = delay * Math.random();
    return Math.min(CAP, delay + jitter);
  }
});
```
