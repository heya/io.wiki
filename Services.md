All services are based on [Service](Service) helper. `io` comes with the following services:

| Name             | Priority | Description |
|------------------|---------:|-------------|
| [cache](cache)   | 50 | Application-level cache. |
| [track](track)   | 40 | Tracking individual requests. |
| [retry](retry)   | 30 | Retry endpoinds. |
| [mock](mock)     | 20 | Serverless client-side mocking of endpoints. |
| [bundle](bundle) | 10 | Bundling several requests in one to improve performance. |

See [How to include](How-to-include) for more details and dependencies.