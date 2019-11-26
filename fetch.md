It is an alternative default transport for making HTTP calls using [fetch()](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API) instead of XHR.

Don't forget to consult [the cookbook](./Cookbook:-fetch) to see working snippets solving simple real-world problems.

# The main API

## `io.fetch.attach()`

Replaces the current default transport with itself.

## `io.fetch.detach()`

Replaces the current default transport with the previous value.

## Defaults and options

Various global defaults, which can be overridden on a per-request basis. The defaults are selected to emulate XHR as close as possible.

### `io.fetch.defaultMode`, `options.fetchMode`

Specifies the default [mode](https://developer.mozilla.org/en-US/docs/Web/API/Request/mode). Default: `'cors'`.

Property `fetchMode` of request options is used to specify it on a per-request basis.

### `io.fetch.defaultCache`, `options.fetchCache`

Specifies the default [cache mode](https://developer.mozilla.org/en-US/docs/Web/API/Request/cache). Default: `'default'`.

Property `fetchCache` of request options is used to specify it on a per-request basis.

### `io.fetch.defaultRedirect`, `options.fetchRedirect`

Specifies the default [redirect mode](https://developer.mozilla.org/en-US/docs/Web/API/Request/redirect). Default: `'follow'`.

Property `fetchRedirect` of request options is used to specify it on a per-request basis.

### `io.fetch.defaultReferrer`, `options.fetchReferrer`

Specifies the default [referrer mode](https://developer.mozilla.org/en-US/docs/Web/API/Request/referrer). Default: `'client'`.

Property `fetchReferrer` of request options is used to specify it on a per-request basis.

### `io.fetch.defaultReferrerPolicy`, `options.fetchReferrerPolicy`

Specifies the default [referrer policy](https://developer.mozilla.org/en-US/docs/Web/API/Request/referrerPolicy). Default: `'no-referrer-when-downgrade'`.

Property `fetchReferrerPolicy` of request options is used to specify it on a per-request basis.

### `io.fetch.defaultCredentials`, `options.fetchCredentials`

Specifies the default [credentials mode](https://developer.mozilla.org/en-US/docs/Web/API/Request/credentials). Default: `'same-origin'`.

The property `fetchCredentials` of request options is used to specify it on a per-request basis.
