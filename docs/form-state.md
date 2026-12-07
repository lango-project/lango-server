# Page authentication and protected form state

A browser App has one current authentication JWT. Identity, policies, password
freshness and session preferences belong to `context token`. All forms on that
page use that same JWT, including dialogs, timers, reports and longpoll requests.
Successful renewal replaces it centrally. Form-specific business metadata belongs
to `context formState`, separately from ordinary `input` values.

```lango
showRecord(input)
    context formState
    formState.set("recordId", input.id)
    return displayRecord(input.id)

saveRecord(input)
    context formState
    recordId = formState.get("recordId")
    # Check the current user's permission and the record version before writing.
    return updateRecord(recordId, input)
```

`get(name)` returns an independent JSON copy or null. `set(name, value)` stores
JSON data; `clear()` removes all fields; `snapshot()` returns an independent map.
State never grants authorization. Reading a protected record ID still requires
current access checks. User and permission information must not be copied here
as a substitute for the session token or live database authorization.

The client sends the selected form's opaque packet in `X-Lango-Form-State`.
Server authenticates and decrypts it before application handlers. Bad packets
return HTTP 400 `InvalidFormState` without invoking the handler. Responses carry
the selected form's resulting packet in the same header when it has state.
An unused empty context does not allocate or transmit a packet. An unchanged packet
is returned byte-for-byte, even when the JWT renews. There is no state keepalive,
JWT expiration field, server-side form registry or per-replica form storage.

The packet uses AES-256-GCM with a fresh random 96-bit nonce and a 128-bit tag.
Encryption keys are domain-separated HMAC-SHA-256 derivations from the configured
JWT key ring; the JWT secret itself is not used directly as an AES key. The
format includes a version and encoded key ID. Authenticated additional data
binds the format to this server purpose, issuer and audience. Encrypted contents
bind to `clientId`, `sessionId`, `userId` and `grantId`. All replicas use the same
key ring. Old packets remain readable while their key remains configured;
removing an old key invalidates its packets. JWT renewal does not re-encrypt old
packets automatically. Limit old-key retention to the application's intended
form lifetime. The encrypted envelope's JSON plaintext is limited to 4096 UTF-8
bytes; encoded request packets are limited to 8192 characters.

Identity or session/grant changes clear the current protected state before it is
published for the new identity. Server marks those changes with the reserved
`X-Lango-Identity-Change: 1` response header. Client clears the page's older form
state before applying new response data. Applications should replace old-user
views as part of their login/logout UI. A current token cannot open another
identity's old packet. Policies and password confirmation can change without
changing the state binding when the client/session/user/grant remain the same.

Protection does not make a packet single-use. A client can replay an older packet
within its binding and retained key lifetime. Use database version checks and
idempotency constraints for business mutations. Do not store large records,
passwords or long-lived credentials here. Decrypted state is request-local, and
changes are published only through a successful response path; it is not a
persistent database transaction or a guarantee against replay.

Lango UI's `Form.formState` accepts an initial map for a new explicit form. The
middleware (or `ui/represent(output)` in custom wrappers) encrypts this map before transmitting a view or control-bearing
command. New child forms start with their own empty state unless configured;
they do not inherit the parent's metadata. Ordinary nested form values continue
to be included in `input`. Broadcast longpoll messages cannot initialize
identity-bound Form.formState maps: fetch such definitions through a normal UI
request instead. This prevents broadcasting sender-bound private metadata.

Deploy matching Server, UI and Client releases together. Move old form-specific
`token.get()`/`token.set()` calls to `formState.get()`/`formState.set()`; retain
identity and page-wide preferences in the token. Existing open pages should be
reloaded after deployment. Ordinary API consumers can continue using custom
JWT claims, but those claims are now page-wide in Lango Client.
