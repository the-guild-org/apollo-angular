---
'apollo-angular': patch
---

`HttpBatchLink` now sets `context.response` on each operation so links can read the shared HTTP
response headers just as they can with `HttpLink`.
