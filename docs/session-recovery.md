# Recovering an existing browser page

A suspended laptop cannot run keepalive timers. Managed-client applications can
recover an expired page token without rebuilding its views, dialogs or sealed
form state. This is separate from startup: normal bootstrap deliberately starts
a new page/session and must not be used to replace the token under existing forms.

## Configure a trusted identity resolver

Declare `recovery="true"` on the middleware used by an exact anonymous Ping
endpoint. This flag is supported by XML middleware declarations and
`Builder.addMiddleware(name, options)`. Recovery and bootstrap cannot be combined;
wildcards, path parameters, protected policies and password-freshness constraints
are forbidden on recovery middleware routes. Ordinary business routes never
accept expired tokens. Managed-client cookie configuration and durable client
storage are required, including the same key ring and database across replicas.

The Ping handler must reconstruct current identity and all page-wide claims from
trusted storage, using the verified `context token.clientId?`. It must not create
a new application client, player, account, wallet, grant or login timestamp when
an existing record is missing. Reject missing, banned, suspended or revoked
identities. Rebuild current policies from the database; do not copy old JWT
permissions. The framework supplies no expired claims to application handlers.
The security example includes a `recover` resolver that restores a current usable
grant regardless of its remember-me setting, without refreshing password age.

`ui.configure()` marks its Ping middleware for recovery automatically. Applications
using manual route XML must enable the flag themselves. Use an application Ping
handler when identity or permissions depend on application storage; the default
no-op Ping can only recover contexts requiring no application claims. UI startup
advertises `recoveryUrl` only for the marked `ui-ping` endpoint.

## Wire protocol and trust boundary

Client sends `{}` to that endpoint with the previous opaque Bearer token and
`X-Lango-Recover: 1`. It sends no form data or formState. The previous JWT's
signature, algorithm, key ID, issuer, audience, temporal shape and not-before are
verified. Expiration is tolerated only in this dedicated flow. The signed result
is continuity evidence, never current authentication or authorization.

The independently validated managed cookie must match the signed client ID and
client proof and have an unexpired database record. Missing, malformed, unknown,
foreign and expired cookies reject recovery; they never register another client.
Server creates clean current claims for that existing client, retaining only the
signed page sessionId and cookie proof. Register and Start are not called.

After the resolver runs, current policies and stable application claims must
match the signed page context. Expiry, issuance, validation time, not-before,
issuer/audience and cookie proof are excluded from the stable-claim comparison;
policy order and whitespace are normalized. Any remaining difference, including
user, grant, player or application-specific identity, rejects with HTTP 409
`RecoveryContextChanged`. This conservative rule can also require reload after
other stable preference changes. The Validate event runs forcibly against the
rebuilt readonly token. Rejection produces no usable replacement token.

A successful reply has `X-Lango-Session: recovered` and the new `X-Lango-Token`.
No auth-change broadcast or DOM replacement is needed: the identity/context are
unchanged. Original formState packets remain bound to the same client, page,
user and grant and are neither weakened nor re-encrypted by recovery. Each
replica can perform this flow independently; no process-local server session is
required. Normal startup and normal API expiration rejection remain unchanged.

## Requests, failure and retries

When token expiration is rejected before application execution, Server adds the
reserved `X-Lango-Retry: unprocessed` marker. The marker is never added for
expiration during/after execution. Applications cannot set this response header.
Only the explicit marker permits one replay of the original request, preserving
its payload and state. Network failures, arbitrary 401s and post-handler expiry
do not prove nonexecution. An ambiguous request is not replayed: the session is
recovered, then the caller receives `RequestOutcomeUnknown` and must check its
result. Domain idempotency and version checks still apply.

The client shares one recovery attempt across Ping, longpoll and active requests.
New writes are held; held polls pause. Ping consumes the recovery result directly;
polls reconnect using the current token. A late old 401 cannot invalidate a newer
page token. A replay cannot start after a newer authentication generation.

Network failures, HTTP 5xx and throttling preserve drafts and formState and keep
writes blocked. There are at most three automatic attempts, with delayed backoff;
a browser online event or an explicit new send can request another controlled
attempt. A permanent 400/401/403/409 rejects the old context and requires an
explicit reload. There is no automatic anonymous bootstrap or new account.

Cookies do not replace database authorization. Signing keys, retained decryption
keys, current grants and application guards remain part of deployment correctness.
