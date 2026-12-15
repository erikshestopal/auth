---
"@yielded/auth": minor
"@yielded/auth-persistence": minor
---

Add the OAuth `client_credentials` grant for confidential machine clients using `Authorization.authorizeClient` and transactional grant storage in `Persistence.clientCredentials`. Require routes, groups, and endpoints to opt in to machine access with `allowClientCredentials`.

BEHAVIOR CHANGE: The token endpoint now returns `invalid_request` instead of `unsupported_grant_type` when `grant_type` is missing. It accepts repeated identical `resource` parameters and returns `invalid_target` when repeated `resource` parameters differ.
