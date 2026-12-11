# Browser startup and session expiration

Managed browser identity requires persistent SQL storage, a required HTTPS
origin and the existing `client` setting. A short-lived access JWT and the
server-owned HttpOnly cookie have different lifetimes. An expired access JWT
never authorizes a request or becomes valid again.

## Bootstrap middleware

Mark a startup middleware explicitly:

```lango
builder.addMiddleware("application-start", {
    module: "@app/startup"
    handler: "start"
    bootstrap: true
})
```

XML middleware declarations accept `bootstrap="true"`. A bootstrap middleware
can serve only exact anonymous endpoints without password freshness requirements.
Server enforces this before listening. It does not recognize UI names or assume
a particular URL. Lango UI's `configure()` registers this flag automatically;
handwritten `ui-start` declarations must include it.

The browser framework sends its cached opaque token as `X-Lango-Startup-Token`
on bootstrap, instead of using it as Authorization. Application client code does
not inspect JWT claims, manage cookies or choose a recovery mode.

* With managed identity, Server ignores this optional hint and uses the live
  cookie record. A valid cookie produces clean claims for the same clientId and
  forces Validate, even if a previous JWT was recently validated. Old permissions,
  user identity, form claims and password timestamps are not copied from the hint.
* Without managed identity, Server verifies the hint as an ordinary JWT. This
  preserves existing JWT-only deployments and local HTTP development. Expired,
  malformed and incorrectly signed hints are rejected.
* A supplied Authorization header is always verified, including on bootstrap.
  Cookie binding must match. An expired Authorization token is not replaced by a
  cookie fallback; updated clients avoid sending it at startup.
* A missing cookie creates a new anonymous client. Unknown, expired, malformed
  and mismatched cookies are rejected. A JWT hint cannot recover somebody else's
  clientId or replace a rejected cookie. Hints on non-bootstrap endpoints are
  rejected with `400 InvalidStartupRequest`.

Cookie continuity does not automatically restore application login. Validate is
still readonly; the application's existing guard can restore a remembered grant
from its authoritative database records before invoking the Start handler.
Revocation, account bans and selected-client logout must be checked there.
`authenticatedAt` must remain the original password-authentication timestamp;
token issuance, cookie continuity and renewal do not refresh it. UI creates a new
sessionId for each successful startup.

## Expiration during use

After signature, issuer, audience and claim-shape checks, an expired token yields
`401` with `{ "error": "SessionExpired" }` and the reserved response header
`X-Lango-Session: expired`. Invalid signatures and other credential failures do
not receive this marker. Expiration detected while completing a request uses the
same result. Never infer that a failed response proves no side effect committed.

Lango Client uses one token per page. Expiration of the current page token
freezes its forms, cancels activities and queued sends, and preserves visible
values. A late expiration response for a superseded token does not freeze the
current page. Late responses and Ping renewals cannot revive frozen forms. The user
gets an explicit Reload page action; the original business request is not
automatically repeated. Reload starts a new bootstrap; it does not replay the old
form submission or promise to preserve the draft after navigation.
Fetch-level HTTP redirects are rejected, including same-origin redirects: they
cannot forward the startup hint or implicitly replay a POST. UI navigation uses
the explicit server commands instead.

The client removes only stored values equal to the expired token. A newer token
from a newer response or authentication generation is retained. Page Ping uses
the same expiration response as ordinary requests.

Expected expiration produces one informational HTTP completion record containing
the request ID and `reason=SessionExpired`. Signature, cookie, origin, validation
and authorization failures retain their warning/error handling. JWTs and cookie
secrets are not logged.

## Replicas and deployment

All replicas share the existing `_lango_clients` SQL table, application grant
tables, and consistent JWT signing/verification configuration. Every bootstrap
reads the live cookie record and current application authorization. No additional
process-local session authority, sticky routing, Redis, or replica messaging is
introduced. The same cookie can bootstrap on another replica; revocation and
cookie rotation are observed through the shared database.

Deploy the matching Server, UI and browser Client versions together, publishing
Server first, then UI and Client. Refresh copied browser assets and update any
handwritten startup middleware declarations. Keep the HTTPS origin and persistent
client configuration enabled behind the TLS ingress.

HTTP/JWT-only development still rejects expired tokens and requires an explicit
reload. Without a valid persistent cookie it cannot securely recover the previous
anonymous clientId or remembered login from an expired JWT or a localStorage ID.

Form-specific metadata is separate from authentication. See [Protected form state](form-state.md).


## Local HTTP development

Managed identity can be explicitly enabled on `http://localhost`,
`http://127.0.0.1` or `http://[::1]` using
`client: {allowHttpLoopback: true}`. Persistent SQL storage and a required,
exact origin are still mandatory. Other HTTP hosts are rejected. The local
cookie is `lango-client-loopback-PORT`, with Path=/, HttpOnly, SameSite=Strict
and the configured Max-Age; it omits Secure. HTTPS continues to use the
Secure `__Host-lango-client` cookie. Cookie expiry/revocation and live DB
binding apply in both modes. The local option is for loopback development;
it does not enable cleartext browser credentials on network hosts.


Managed-client pages may instead enable [suspended-page recovery](session-recovery.md)
through marked Ping middleware. This dedicated protocol preserves an existing
page only after current cookie identity and application authority are rechecked.
The expiration/reload behavior above remains the fallback for deployments without
recovery and for rejected continuity.
