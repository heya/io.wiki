It is an alternative default transport for making HTTP calls using [fetch()](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API) instead of XHR.

# The main API

## `io.fetch.attach()`

Replaces the current default transport with itself.

## `io.fetch.detach()`

Replaces the current default transport with the previous value.

## Defaults

Various global defaults, which can be overridden on a per-request basis. The default are selected to emulate XHR as close as possible.

### `io.fetch.defaultMode`

Specifies the default [mode](https://developer.mozilla.org/en-US/docs/Web/API/Request/mode). Default: `'cors'`.

Property `fetchMode` of request options is used to specify it on per-request basis.

### `io.fetch.defaultCache`

Specifies the default [cache mode](https://developer.mozilla.org/en-US/docs/Web/API/Request/cache). Default: `'default'`.

Property `fetchCache` of request options is used to specify it on per-request basis.

### `io.fetch.defaultRedirect`

Specifies the default [redirect mode](https://developer.mozilla.org/en-US/docs/Web/API/Request/redirect). Default: `'follow'`.

Property `fetchRedirect` of request options is used to specify it on per-request basis.

### `io.fetch.defaultReferrer`

Specifies the default [referrer mode](https://developer.mozilla.org/en-US/docs/Web/API/Request/referrer). Default: `'client'`.

Property `fetchReferrer` of request options is used to specify it on per-request basis.

### `io.fetch.defaultReferrerPolicy`

Specifies the default [referrer policy](https://developer.mozilla.org/en-US/docs/Web/API/Request/referrerPolicy). Default: `'no-referrer-when-downgrade'`.

Property `fetchReferrerPolicy` of request options is used to specify it on per-request basis.

### `io.fetch.defaultCredentials`

Specifies the default [credentials mode](https://developer.mozilla.org/en-US/docs/Web/API/Request/credentials). Default: `'same-origin'`.

Property `fetchCredentials` of request options is used to specify it on per-request basis.

