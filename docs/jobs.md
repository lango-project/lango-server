# Internal job configuration

Server can describe internal job targets without exposing them over HTTP. Execution and queue integration belong to Lango Boss; Server has no dependency on that package.

```xml
<routes>
    <job path="/reports/create"
         module="@app/reports"
         handler="createReport"
         queue="reports"
         policy="login"/>
</routes>
```

Job targets require exact paths, a module, an exported handler name, and a queue name. Path parameters and wildcards are not supported for job targets. Duplicate job paths are rejected. Job and HTTP paths are separate namespaces.

Groups and npm route includes work as for endpoints. Jobs inherit group module, policy, and password freshness settings. Unknown attributes and nonempty job elements are rejected. `job` is reserved and cannot be registered as a custom HTTP middleware.

Programmatic configuration supports `builder.job(spec)` and `group.job(spec)`. Both return the receiving builder/group. Declaring a job does not start a worker or invoke its handler.

The package exports two synchronous configuration readers:

- `readDatabaseConfiguration(directory)` reads the application's `deploy.xml` and returns its normalized database settings, or null when no database is configured. Relative SQLite paths and PostgreSQL environment variables use the same rules as Server.
- `readJobRoutes(directory)` returns resolved internal job targets, including inherited policies and centrally configured password freshness requirements. It rejects unknown policies when a policy registry is present.

These readers do not start HTTP or open database connections. They validate JWT section structure but do not resolve JWT environment secrets or read signing-key files; HTTP deployment continues to resolve and validate those credentials normally. They still parse deployment XML and resolve modules from the application directory. A module's handler export is checked during execution preparation, not by these configuration readers.

The database reader returns a connection URL that may contain credentials. Treat its result as internal configuration and do not serialize or log it.

## HTTP-free executor

`new server/Executor(directory, settings)` prepares a separate worker pool for registered internal jobs. It reads the same database and job route configuration as the application, without starting an HTTP listener, JWT service, browser identity restoration, or HTTP lifecycle events.

```lango
import js "@lango-project/lango-server" as server

createExecutor(directory)
    return new server/Executor(directory, {
        identity: {
            module: "@app/identity"
            handler: "resolveExecutionIdentity"
        }
        workers: 2
        maxQueue: 64
        timeoutMs: 900000
        startupTimeoutMs: 30000
        shutdownTimeoutMs: 30000
    })
```

`identity` is mandatory. Its exported function and every registered job handler are loaded before `start()` resolves. Worker count, queue capacity, and timeouts are independent of HTTP settings. All timeouts are milliseconds; `timeoutMs` includes time waiting in the executor's local queue. Closing stops admission, drains accepted work within the shutdown limit, and releases the pool. A second start is rejected; repeated close is safe.

`start()`, `execute(task)`, `authorize(task)`, and `close()` return Promises. The executor does not connect to pg-boss, retry jobs, create schedules, or automatically wrap a handler in a database transaction. Those responsibilities remain with the queue integration and application.

`execute(task, options)` additionally accepts an optional native `signal` (AbortSignal) and a positive `timeoutMs` override for this attempt. The override replaces the executor's default deadline; Boss uses trusted claimed-job expiration metadata. An already-aborted or subsequently aborted signal rejects with `ExecutionAborted` and `permanent: false`, and removes the signal listener when execution settles. Aborting a running task terminates its local worker; aborting queued work prevents its invocation.

### Trusted execution task

```lango
task = {
    id: "job-id"
    path: "/reports/create"
    input: {
        reportType: "daily"
    }
    attempt: 1
    source: {
        kind: "user"
        clientId: "client-id"
        userId: "user-id"
        grantId: "grant-id"
    }
}
```

Only trusted host code may construct this envelope. Never forward an HTTP request body as an execution task. The eventual queue producer must derive `source` from trusted context; it must not accept identity or module selectors from job input.

`id` and a registered exact `path` are required. `input` must be a JSON map; `attempt` defaults to 1. Unknown task fields are rejected. The module, handler, queue, policy, and password freshness requirements come exclusively from the registered target.

A user source requires `clientId`. `userId` and `grantId` identify the original authenticated principal when present. An anonymous source omits them. Identity references are nonempty strings. A system source has only `kind: "system"` and `identity: "job_user"`; browser identity fields cannot be mixed into it. JWT, cookie, and client proof fields are rejected.

### Live identity provider

Each attempt invokes the configured provider once, in its database and job/log scope, before invoking the handler. Its argument is a map with:

- `source`: the trusted source references above.
- `route`: readonly `path`, `queue`, `policy`, and `reauthSeconds` metadata.

For a user source, return a map containing the same `clientId`, `userId`, and `grantId` references, a `policies` array, and optionally the real `authenticatedAt` timestamp in milliseconds. For a system source, return the matching `identity` profile and its explicit `policies`, without browser identity fields. Profile configuration and current permissions belong to application code; there is no implicit system administrator.

The provider must read current bans, revocations, grants, and permissions from the application's live data. Returning null or false rejects execution permanently. A provider exception is a temporary execution failure. A controlled rejection can use `job.reject(code)`. Missing provider exports fail preparation; an unknown profile must be rejected by the provider before a handler runs.

`authorize(task, options)` performs the same live identity, policy, and freshness checks as execution, then resolves with null without invoking the target handler or queue factory. It accepts the same task format and deadline/cancellation options. The identity provider sees `job.checking? == true` during this preflight and false during execution; it must apply the same authorization rules in both cases. Lango Boss uses this operation to validate scheduled system profiles before activating cron. Preflight success does not cache authority or grant future execution: every actual attempt is checked again.

Server verifies that identity references match the source, checks the target's current policy, and enforces its password freshness requirement. It never substitutes the current time for `authenticatedAt`, extends a browser JWT, creates a login challenge, or changes identity to the operator requesting a retry.

The resulting `context token` is readonly and exists only for the attempt. It supports normal token readers such as `get`, `hasPolicy`, and `policies?`. It is not a signed browser token and has no browser expiry or renewal lifecycle. HTTP applications can reuse the same application identity service; the executor does not replace or implicitly invoke the HTTP Validate event.

### Handler scope and outcomes

Handlers have a SQL database scope, a readonly execution token, a job context, and a log context. These contexts also reach nested Lango callbacks. HTTP request/response contexts are absent.

`context job` exposes readonly `id?`, `path?`, `queue?`, `attempt?`, `checking?`, and a copied `source?`. `job.reject("InvalidReport")` throws a controlled permanent rejection. Job log messages include job ID, path, queue, attempt, and source identity references. Input data and tokens are not automatically included in logs.

On success, `execute(task)` resolves with the serialized handler output. `false`, null, and objects containing fields such as `status: 401` are ordinary successful values. Cyclic or otherwise unsupported output is an execution failure. Open transactions are rolled back and rejected as `UnclosedTransaction`; explicit application commits remain committed even if later work fails.

On failure, `execute(task)` rejects with an Error. Controlled rejection codes, `IdentityRejected`, `IdentityChanged`, `Forbidden`, and `ReauthenticationRequired` have `permanent: true`. Handler/provider exceptions have `code: "ExecutionFailed"` and `permanent: false`; a deadline has `code: "ExecutionTimeout"` and `permanent: false`. Startup, admission, pool, and worker-crash errors also reject; callers must not infer success from a missing result or from a missing HTTP status.

Attempt deadlines abort the pool task and terminate blocking local code. The pool can replace a crashed or aborted worker. Pending database transactions are released when its connection closes; committed writes and external side effects cannot be undone. The executor provides no exactly-once guarantee.

## Queue provider integration

`withDatabase(directory, action)` opens the application's configured database, invokes `action()` in a SQL/context scope, waits for its return value or Promise, and closes the scope and connection. Lango callbacks inherit that scope. It does not start a transaction automatically: use normal SQL transaction functions when needed. Returning with an open transaction rolls it back and rejects with `UnclosedTransaction`; an exception also releases pending work. It creates no HTTP, token, or job scope, and should only be called by trusted host integration code. Boss uses it for atomic schedule reconciliation outside a handler.

`builder.provideQueue(spec)` registers a single trusted factory with `module`, `handler`, and optional JSON-map `options`. The module resolves from the application directory; its handler export is checked before listening. Duplicate provider registration and unknown fields are rejected. Boss uses this hook; Server does not import Boss.

The factory runs in the current database/token scope and returns a synchronous sender. Server supplies it as `context queue` before HTTP Register, Validate, middleware, and handler execution. Request events receive a new sender bound to their own audit database scope. A factory error fails handler preparation; an audit factory error is logged while preserving the prepared HTTP response.

Executor settings accept the same `queueProvider` descriptor. The factory runs after live identity and target authorization have succeeded and before the job handler runs. Nested Lango callbacks inherit the sender with the rest of their context.

The internal PostgreSQL scope exposes `db.invoke(spec, input)` for trusted integration code. The descriptor selects an application module and exported handler. Its asynchronous handler receives a native `executeSql(text, parameters)` adapter and the input, while application code waits synchronously through the existing database worker bridge. The adapter executes on the SQL scope's existing PostgreSQL client, including its current transaction; no second pool connection is substituted.

Database extensions must not open/close the client or issue their own transaction boundaries. The caller owns begin/commit/rollback. SQL errors mark the transaction failed even if an extension catches them. Extension lookup/application errors do not, by themselves, make a healthy client unusable. Closed scopes and non-PostgreSQL adapters reject invocation. Do not obtain extension descriptors from untrusted input.
