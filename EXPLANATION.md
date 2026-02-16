## What was the bug?
`Client.request` did not refresh API auth tokens when `oauth2_token` was a plain dictionary. In that case, the request was sent without an `Authorization` header.

## Why did it happen?
The refresh condition only triggered for missing tokens or expired `OAuth2Token` instances. A non-empty dict is truthy and not an `OAuth2Token`, so it bypassed refresh and also failed the header-setting branch.

## Why does your fix solve it?
The condition now treats anything that is not an `OAuth2Token` as invalid and refreshes it:
- `None` -> refresh
- `dict` or any other object -> refresh
- expired `OAuth2Token` -> refresh
- valid `OAuth2Token` -> reuse

After refresh, the token is an `OAuth2Token`, so the `Authorization` header is consistently set. The new regression test reproduces the broken dict-token path and now passes.

## One realistic case / edge case your tests still don’t cover
The tests do not cover failures inside `refresh_oauth2` (for example, token endpoint/network errors). Error propagation and retry behavior are still unverified.
