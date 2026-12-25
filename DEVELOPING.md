# Developing & integrating

This document covers `smard-cli` as a **TypeScript library**, plus its
architecture, testing and release setup. If you just want to use the
command-line tool, start with the **[README](README.md)** and
**[Usage.md](Usage.md)** instead.

The package ships both a CLI (`smard`) and a typed API client (`SmardClient`)
for the [SMARD chart-data API](https://smard.api.bund.dev/) (`www.smard.de`).

**Design goals**

- **Zero runtime HTTP dependencies** — built on Node's built-in `http`/`https` (no axios, no fetch polyfill).
- **One small dependency** for the CLI: [`commander`](https://github.com/tj/commander.js).
- **Strongly typed** — typed client surface, series shapes, and region/resolution enums.
- **Well tested** — unit tests on Node's built-in test runner (`node --test`), every HTTP response mocked.
- **Read-only, no auth** — the SMARD chart-data API needs no key; this client only reads.

## Build from source

```bash
npm install
npm run build        # compiles every workspace (tsc -b) to its dist/
```

Run the locally built CLI without a global install:

```bash
node apps/cli/dist/src/cli/index.js --help    # or: npm start -- --help
# or, after `npm link --workspace apps/cli`:
smard --help
```

## Library usage

```ts
import { SmardClient, SmardApiError, FILTERS, getGenerationMix, getPrices, getSeries } from "@maschinenlesbar.org/smard-cli";

const client = new SmardClient(); // defaults to https://www.smard.de

const windows = await client.timestamps(410, "DE", "week"); // number[]
const data = await client.series(410, "DE", "week", windows.at(-1)!);
console.log(data.series.length, "points");

// Or in one call:
const latest = await client.latest(4068, "DE", "hour");

try {
  await client.series(410, "DE", "hour", 1);
} catch (err) {
  if (err instanceof SmardApiError) console.error(err.status, err.detail);
}

// The skills' use cases, with their traps built in (see "MCP server" below): the newest settled
// period, never the null tail; Berlin calendar periods; the current price, not the last published.
const mix = await getGenerationMix(client); // the newest settled day, renewable share
const prices = await getPrices(client, { zones: ["DE-LU", "FR"] }); // today, quarter-hourly
const load = await getSeries(client, { series: "Netzlast", from: "2026-11-01", to: "2026-11-14" });
```

### Client options

```ts
new SmardClient({
  baseUrl: "https://www.smard.de",
  timeoutMs: 15_000,          // 0..MAX_TIMEOUT_MS (0 = no timeout)
  maxRetries: 3,              // 0..MAX_RETRIES (10); 429 / 503 are retried (Retry-After, else linear backoff)
  maxResponseBytes: 50 << 20, // abort responses larger than 50 MiB (0 = unlimited)
  userAgent: "my-app/1.0",    // a header value: no control characters, nothing above U+00FF
  transport: customTransport, // inject your own HTTP transport
  onWarning: (message) => console.warn(message), // an answer delivered changed (U+FFFD), see below
  bigIntegerKeys: new Set(["_version_"]), // members whose numbers may pass 2^53: delivered as strings
});
```

**Exact answers.** A number a double can't carry exactly is a `SmardParseError`, never a
changed value (see "Input checks" below). A member named in `bigIntegerKeys` (a set or list of
non-empty member names, copied; default none, and SMARD needs none: its values are decimals and
its timestamps epoch milliseconds) is the one exception: its number value is delivered as its
exact literal, as written, as a JSON string (`"1858054135406919680"`, `"5"`), whatever its size,
so its type is stable. The engine does both in one linear scan of the text before `JSON.parse`
(`scanNumbers`, which quotes the declared values in place; no reviver).
Text is never changed silently either: bytes that aren't valid in the answer's charset and lone
surrogates written as JSON escapes (`\ud800`) become U+FFFD (the result is well-formed, so `jq`
reads the CLI's output), and `onWarning` gets one message naming the count and the request; the
CLI logs it as a `WARN` record of `smard.api`. One bad character never sinks a whole answer.
A body too large to become one string (512 MB and more, possible only with
`maxResponseBytes: 0` or `--max-response-bytes 0`) is a `SmardParseError`, `GET <url>: the
answer is too large to read as text (N bytes; the longest string is 536870888 characters).`,
not a plain `Error` ("Unexpected error" in the CLI); an error status with such a body keeps its
`SmardApiError`, without the body.

Every option is declared `?: T | undefined`, and `undefined` means the default, as an
omitted option does: a consumer compiled with `exactOptionalPropertyTypes` can write
`{ baseUrl: process.env.SMARD_BASE_URL }` (`packages/client/test/types.test.ts`).

### Methods

`client.timestamps(filter, region, resolution)`, `client.series(filter, region, resolution, timestamp)`,
`client.latest(filter, region, resolution)`, `client.tableData(filter, region, timestamp)`.
The `FILTERS` array and the `RegionValues` / `ResolutionValues` / `FilterGroupValues` enums are
exported for reference; `filtersByGroup(group?)` returns the catalogue or one group of it as a
new array, so sorting it leaves `FILTERS` as it is (what `smard filters --group` prints) and throws `SmardValidationError` for an unknown group instead of
returning an empty list.

> **Input checks.** Every `SmardClient` method checks its arguments before any
> request: `filter` and `timestamp` must be non-negative safe integers (so `-1`,
> `1.5`, `NaN`, `Infinity`, a string or an integer beyond `Number.MAX_SAFE_INTEGER`,
> which would be rounded to another file, are refused; past 2^53 the reason names the
> range, `Expected an integer from 0 to 9007199254740991.`, also for a digit string the
> CLI reads, and an integer option past 2^53 is `Must be <= <max>.`), `region` must be one of
> `RegionValues` and `resolution` one of `ResolutionValues` (exact case). A region, a
> resolution and a filter group are tokens (`tokenProblem`, `normalizeToken`, D8 of the
> 2026-10-21 fix plan): surrounding whitespace is trimmed and the value sent in composed
> Unicode (NFC), so `" DE "` requests `DE`; a blank value (or one of only invisible
> characters or combining marks), a lone surrogate and any control or format character (a
> zero-width space, a soft hyphen, a bidi control) are refused, the reason naming the
> character. The digits of a filter id or timestamp the CLI parses are refused the same way
> before "not a number". Every refused value is quoted visibly (`quoteValue`: `"D\u200bE"`,
> cut at 500 characters with the "…" after the quote).
> A bad argument rejects with `SmardValidationError` — the same message the CLI
> prints, e.g. `Invalid region "de". Expected one of: DE, AT, …` or `Invalid region:
> "D\u200bE" contains an invisible or control character (U+200B).` — and sends no
> request, so a typo is never mistaken for SMARD's "no data" 404. The rules are
> exported (`nonNegativeIntegerProblem`, `regionProblem`, `resolutionProblem`,
> `assertId`, `assertRegion`, `assertResolution`, `tokenProblem`, `normalizeToken`, and
> the kit's `textProblem`, `normalizeText`, `splitList` and `listProblem`, which no method
> needs: SMARD takes no free text and no list) and the CLI calls the same ones.
> Commander's own echo of a refused option value shows the same characters escaped
> (`escapeCommanderError`, `run.ts`).
> Every argument is still `encodeURIComponent`-escaped and the engine's `buildUrl`
> refuses a `.` / `..` segment, as defence in depth.
>
> Likewise, every **response** is checked against its documented shape, because
> SMARD answers a triple or window without data with a 404 — never with an empty or
> absent file — so any other 2xx body is an error page or a changed format, and a
> `SmardParseError` (CLI exit 1), never data:
>
> - `timestamps()`: a JSON object with a `timestamps` array of safe integers.
> - `series()` / `latest()` (`checkSeriesResult`): `{"meta_data": {…}, "series":
>   [[epochMs, number|null], …]}` — every point a two-element array of a
>   non-negative safe-integer timestamp and a finite number or `null`. `null`, `{}`,
>   an error object, string values (`"80"`, which jq sorts above every number) and
>   short or long tuples are refused.
> - `tableData()` (`checkTableResult`): `{"meta_data": {…}, "series": [{"values":
>   [{"timestamp": epochMs, "versions": [{"value": number|null, …}]}]}]}`; extra keys
>   (a version's `info`) are kept.
>
> `latest()` on an index that lists no windows throws a `SmardParseError` rather than
> returning a made-up empty result (`GET <url of the index>: the index lists no windows, so
> there is no newest window to fetch.`; CLI exit 1, an ERROR record of `smard.api`).
>
> Before any shape check, `getJson` refuses a body with a number `JSON.parse` can't
> carry exactly (`firstInexactNumber`): one out of a double's range (`1e400` would
> become `Infinity`, printed as `null`), one past 2^53 that would print as another
> number (`12345678901234567890`, in any written form), a non-zero one too small
> for a double (`1e-400` would become `0`), and a subnormal one (below
> 2.2250738585072014e-308) that does not print as written (`3e-324` would become
> `5e-324`). The message is `GET <url>: the number <N> cannot be represented
> exactly.` (`SmardParseError`, exit 1).
>
> Every error about an answer names the request like a network error does: `GET <url>: …`,
> the full request URL with userinfo redacted and cut at 500 characters — `GET <url>: the
> answer is not valid JSON (expected JSON, got Content-Type "text/html").`, `GET <url>:
> empty response body.`, `GET <url>: unsupported response charset "…".`, `GET <url>:
> unexpected response shape: expected …`, `GET <url>: malformed data file: …` (or
> `malformed index`, `malformed table_data file`). `checkSeriesResult(body, request)` and
> `checkTableResult(body, request)` take that `GET <url>` as their second argument. A custom
> transport that resolves with something that is no `HttpResponse` is a `SmardNetworkError`
> of the same form: `GET <url> failed: the transport returned an invalid response (…)`.
> Past 2^53 and below the normal range the number as printed (`String(value)`) is
> compared with the number as written, so `1E23` and `5e-324` pass; in between a decimal
> fraction keeps a double's precision, so SMARD's millisecond timestamps and decimal
> values pass unchanged.

## Architecture

The repository is an **npm workspace** with two folders: `apps/` holds the programs it
publishes, `packages/` the libraries they are built from.

```
package.json         # private workspace manifest: no version, never packed
apps/cli/            # @maschinenlesbar.org/smard-cli — the published package
  package.json       # its version, bin, files (no workspace package in dependencies)
  src/index.ts       # library entry: re-exports @maschinenlesbar.org/smard-client
  src/cli/           # the CLI (below)
  test/              # CLI tests and every conformance-*.test.ts
packages/client/     # @maschinenlesbar.org/smard-client — private, shipped inside the CLI's tarball
  src/               # the API client (below)
  test/              # tests that only touch the client, + the transport helpers and fixtures (a mock of the API)
apps/mcp/            # @maschinenlesbar.org/smard-mcp — the MCP server, released with the CLI
packages/log/        # the log records (text/jsonl), shared by both apps
tools/image/         # the container images of both apps (build, push, smoke, SBOM)
tools/interop/       # the built MCP server against the official MCP client (own lockfile)
tools/pack/          # prepack/postpack: ship the client (dist/node_modules) and commander in the tarball
tools/bump.mjs       # version bump + commit + tag of every published app (npm run bump)
tsconfig.docs.json   # TypeDoc only: the package entry, with the client read from its sources
```

- **The client is its own package** so the MCP app shares it with the CLI. It is
  never published on its own: `apps/cli`'s `prepack` copies it into
  `apps/cli/dist/node_modules/`, where the CLI's imports find it, and the tarball ships it
  as plain files — so npm lists only commander (bundled) as a dependency, never the
  private client. `apps/cli/package.json` therefore doesn't name the client; prepack finds
  it through `apps/cli/tsconfig.json`'s project references. The library
  entry re-exports the client's `"."`, so `import { SmardClient } from
  "@maschinenlesbar.org/smard-cli"` is unchanged.
- **The client's exports:** `"."` is the public library surface (`src/index.ts`);
  `"./internal/*"` maps to any module (`…/smard-client/internal/engine`) for what the
  CLI needs beyond that; `"./test/*"` reaches the client's test helpers from the CLI's
  tests (not bundled). Only `"."` is part of the library.
- **Dependencies point one way:** the app depends on the client, the client on nothing
  in the workspace.
- **The version lives in `apps/cli/package.json`** (and, the same, in `apps/mcp/package.json`).
  The root has none; a plain `npm version` at the root is refused. Release with
  `npm run bump -- <patch|minor|major>`, which bumps every published app together, commits (the
  bare version as the message) and tags `vX.Y.Z`.
- **TypeScript:** `tsconfig.base.json` holds the compiler options; every workspace has a
  `tsconfig.json` (`src/`) and a `tsconfig.test.json` (`test/`), and the root
  `tsconfig.json`/`tsconfig.test.json` reference them, built with `tsc -b`.

The client (`packages/client/src/`) and the CLI (`apps/cli/src/`):

```
packages/client/src/
    enums.ts     # Region/Resolution value sets + the filter catalogue (FILTERS)
    types.ts     # response interfaces (TimestampIndex, SeriesResult, TableResult)
    query.ts     # dependency-free query-string builder
    http.ts      # the Transport interface + default node:http/https transport
    engine.ts    # URL building, retry/backoff, JSON/raw decoding, error mapping
    errors.ts    # SmardError / SmardApiError / SmardNetworkError / SmardParseError / SmardValidationError
    validate.ts  # input rules (Problem functions) + assertValid, shared with the CLI
    client.ts    # SmardClient — the chart-data surface over the engine
    operations.ts # the skills' use cases: getGenerationMix / getPrices / getSeries / listSeries / listWindows
    index.ts     # the client's public surface (the library entry re-exports it)
apps/cli/src/cli/
    io.ts        # injectable I/O seam (stdout/stderr/file), the logger and the clock
    log.ts       # the stderr log: records with ts, level, topic; --log-format text|jsonl
    shared.ts    # option parsers, global-option resolver, action()
    output.ts    # the JSON renderer: escapes DEL, C1 and bidi controls (isBidiControl), --compact, a too-deep answer as an OutputError
    commands/    # chart (timestamps/series/latest/table) + catalogue commands
    program.ts   # assembles the commander program from injectable deps
    run.ts       # parses argv -> exit code (no process.exit; testable)
    index.ts     # #! bin shim
```

**Design notes**

- The HTTP layer is a single `Transport` function (`(req) => Promise<HttpResponse>`). The default
  uses `node:http`/`node:https`; tests inject a mock. This keeps the client free of any HTTP framework.
- The CLI is built around injectable `CliDeps` (client factory + I/O), so the whole program can be
  driven in-process by tests with a mocked client and captured output — no subprocesses.
- The API accepts any integer filter id, so the client and the CLI accept any non-negative integer
  and use the `FILTERS` catalogue only for the `filters` listing and documentation.
- **Network policy.** Redirects are **never followed** (a deliberate blueprint
  divergence): any `3xx` falls into the non-2xx branch and surfaces as a
  `SmardApiError`, so there is no cross-origin hop on which anything could leak
  (and, being keyless, nothing to leak). The base-URL rules live in one place,
  the library's `baseUrlProblem` / `validateBaseUrl` (`engine.ts`), checked on the
  value as passed: an absolute URL, an `http:`/`https:` scheme, no query (`?`) or
  fragment (`#`) (the API path is appended to it as a string), no surrounding
  whitespace, no control character (the URL parser drops an inner tab or line break
  silently, so another path would be requested; one a path or password needs is
  written percent-encoded, `%09`), no `%` in the userinfo that isn't an escape (a literal `%` is
  written `%25`; Node would fail every request with "URI malformed"), no backslash (WHATWG ends
  an http(s) host at one, text-based code reads on: `https://u:pw@a.example\@b.example`), and
  the scheme followed by exactly `//` and the host (`http:host`, `http:/host`, `http:///host`
  are refused: WHATWG repairs them silently into another URL). `validateBaseUrl` returns the
  URL as WHATWG parses it (`URL#href`: host lower-cased, a default port dropped), without
  trailing slashes, and the engine requests that spelling, so a transport that reads the URL as
  text reaches the host every check names. `credentialsIn` reads a special scheme's userinfo
  after any slashes and backslashes, and ends it at a backslash too, as WHATWG does. The `RequestEngine` constructor throws a `SmardValidationError` for
  a bad base URL — a configuration error, not a `SmardNetworkError` — so a library
  caller's custom `Transport` never receives one, and the `--base-url` option
  parser (`parseBaseUrl`) calls the same rule to make it a usage error at parse
  time. The default transport (`http.ts`) still checks the scheme of every request
  URL (`SmardNetworkError`); its message shows the URL with the userinfo redacted, one typed
  without its scheme (`user:pw@host`, `TOKEN:@host`) included, and names a protocol only
  when the URL spells `<scheme>://`. Userinfo (`https://user:pw@mirror`) is kept and sent
  as Basic auth, but `redactUrl` shows it as `***` in every error message and in
  `SmardApiError.url`, and no base-URL rejection echoes the value or a part of it (a scheme is
  named only when the value spells `<scheme>://`: a scheme-less `TOKEN:@host` parses with the
  token as its scheme, and is refused as `Expected an absolute http(s) URL.`).
- **Output redaction (CLI).** Commander repeats a rejected option value in its usage
  error (`option '--base-url <url>' argument '…' is invalid`), and the CLI's own
  messages echo rejected arguments. `run()` therefore starts with
  `withRedactedOutput(deps, argv)`: it collects the exact userinfo of every URL in an argv
  token and in the value part of `--opt=value` tokens (`credentialsIn`, which also finds it
  in URLs that don't parse) — wherever the URL starts in the argument (`urlsWithin`:
  padded, after a dash, inside a phrase), and in the argument's percent-decoded form too —
  and also replaces the userinfo in its percent-encoded form. Each `://` is found with `indexOf` and its scheme by walking back, so the search stays linear in a long argument, and at most 64 URLs are read from one argument. Only a URL with a scheme
  counts (a bare `a:b@c` is a region, a User-Agent or a search text as often as a
  credential), except as the `--base-url` value, where a `user:password@host` typed
  without its scheme is still a credential; and every line printed on stdout or stderr has those strings replaced by `***`
  (`redactCredentials`), with a pattern-based backstop (`redactUrlUserinfo`, in the client's
  `errors.ts`: one linear pass, each `://` found with `indexOf` and its scheme by walking back;
  the scheme regex it replaced was tried at every word start and was quadratic on a run such as
  `a.a.a.…` in an answer, which held the CLI for seconds past `--timeout`). A pattern alone can't
  delimit a password that holds a space, quote, `#`, `?` or `/`; the exact strings
  can. The log replaces them in each record's *message* (`redactionFor`), before the
  record is cut and escaped, and writes the record to the raw stderr: the frame (time,
  level, topic) is never touched, and a password with DEL, C1 or bidi characters is
  matched in its raw form. `apps/cli/test/conformance-p1-cli-redaction.test.ts` checks ten such passwords in
  seven URL shapes on every echo path.
- **Plain `http:` warning (CLI).** `cleartextProblem(baseUrl, secrets?)` (`engine.ts`,
  exported) returns one sentence when requests to `baseUrl` would travel unencrypted —
  `requests to <host> are sent unencrypted (http:, not https:)`, or `the base URL's
  credentials are sent unencrypted to <host> (http:, not https:)` with userinfo — and
  `undefined` for `https:`, an unparseable URL and loopback hosts. `<host>` is `url.host`,
  never the userinfo. The `action()` wrapper logs it as a `WARN` record of `smard.http`
  on stderr once per run, before the client is built, for every command that contacts the API (the
  offline `filters`/`regions`/`resolutions` pass `makesRequests: false`), and after the
  command's positional arguments are parsed with the library's checks (`parse`), so
  help, version and usage errors — commander's and a bad filter, region, resolution or
  timestamp — never warn, stdout and the exit code are unchanged, and the library
  never warns. `apps/cli/test/conformance-p20-cleartext-warning.test.ts` is the shared check (P20).
- **README links (P21).** README.md ships in the npm tarball and is shown on npmjs.com,
  so a relative link in it must point to a file the package ships (`files` in
  apps/cli/package.json); any other document is linked by its absolute GitHub URL.
  `apps/cli/test/conformance-p21-readme-links.test.ts` checks every relative link.

  A base URL (`--base-url`, and the environment variable where the CLI reads one) is read as
  a URL however its scheme is typed (`typedUrlCredentials`): missing (`alice:pw@host`) or
  mistyped (`http//alice:pw@host`, the colon left out, whose userinfo is everything between the
  first slashes and the last `@`), so commander's echo of a refused one shows no password.

### Library / technical terms

**API client.** [`SmardClient`](packages/client/src/client.ts) — the typed wrapper over
the chart-data endpoints. Usable as a library independently of the CLI.

**Transport.** A single function `(HttpRequest) => Promise<HttpResponse>`
([`http.ts`](packages/client/src/http.ts)). The default uses Node's built-in
`http`/`https`; tests inject a mock. This is the only HTTP seam.

**Request engine.** [`RequestEngine`](packages/client/src/engine.ts) — builds URLs,
serialises queries, applies retry/backoff, decodes JSON/raw responses and maps
errors. Sits between the client and the transport.

**RawResponse.** The engine's raw result: `{ data: Buffer, contentType, status }`
— raw bytes, never lossily decoded. `getJson` decodes them by the charset the
`Content-Type` names (UTF-8 when it names none; SMARD sends none) with
`TextDecoder`, which drops a leading byte order mark; an unknown charset label is a
`SmardParseError`. Bytes not valid in the charset become U+FFFD, reported through
`onWarning` (see "Exact answers").

**Closed pipes.** The bin shim installs `handleOutputErrors()` (`io.ts`) before
`run()`: an EPIPE on stdout (`| head`) exits 0 quietly, an EPIPE on stderr is
ignored so a failed run keeps its exit code, and any other stdout error is an ERROR
record of `smard.output` (`Could not write to stdout: …`) and exits 1. `apps/cli/test/conformance-p7-pipes-exit-codes.test.ts`
runs the built bin to check it.

**CliDeps / CliIO.** The dependency-injection seam for the CLI
([`io.ts`](apps/cli/src/cli/io.ts)): a client factory plus an I/O object (`out`/`err`/…).
Lets the whole CLI run in tests with a mocked client and captured output — no
subprocess.

**Retry / backoff.** The engine automatically retries transient `429`
(rate-limited) and `503` responses, and connections reset mid-request
(`ECONNRESET`, `EPIPE`, `ECONNABORTED`, undici's `UND_ERR_SOCKET`, anywhere in the
error's `cause` chain), up to `maxRetries` / `--max-retries` (default
`2`; an integer from `0` to `MAX_RETRIES`, 10 — the engine rejects anything else
with `SmardValidationError`, and the CLI's parser uses the same constant). Each
retry waits `retryDelayMs * attempt` (linear backoff, `retryDelayMs` an integer
`0`–`30000`, default `200`), or the response's `Retry-After` — delay-seconds or an
IMF-fixdate HTTP-date, parsed by `parseRetryAfter` — when that is longer: the
header can lengthen a wait, never shorten it, so `Retry-After: 0` or a date in the
past never makes a zero-delay burst. A `Retry-After` longer than
`MAX_RETRY_AFTER_MS` (30 s) is not retried: the `SmardApiError` surfaces at once,
says "the server asked to retry after N s, longer than the 30 s the client waits;
not retried" and carries `retryAfterMs`. After spent retries the message ends
"(after N retries)" and `SmardApiError.retries` holds the count.
`SmardApiError.isRetryable` flags these statuses
(`apps/cli/test/conformance-p6-retry-policy.test.ts`).

Each retry is announced: the engine option `onRetry(event: RetryEvent)` (exported type:
`{ retry` (1-based), `maxRetries`, `delayMs`, `status?` (absent for a reset), `url` (userinfo
redacted) `}`) is called once per retry right before the sleep, never when there is none, and
a throw in it is swallowed. The CLI's `action()` sets it to log one `WARN` record of
`smard.http`, `HTTP 503 from <host>: retry 1 of 3 in 2 s` (`retryMessage`; host only, whole
seconds, ms under 1 s). Tests: `apps/cli/test/retry-log.test.ts`.

**maxResponseBytes.** A hard cap (default 100 MiB; `0` = unlimited) on response
body size, defending against memory exhaustion; a breach aborts the request with
`SmardResponseTooLargeError`, whose message names `maxResponseBytes` and
`--max-response-bytes`. The default transport joins small chunks as they arrive (at most 1024
or 64 KiB unjoined), so the memory an answer holds follows its bytes, not the number of chunks a
server sends it in.

**The transport contract (engine-enforced).** The engine holds the documented
limits for any transport, not only the built-in one
(`apps/cli/test/conformance-p5-transport-contract.test.ts`): it runs every call under the
`timeoutMs` deadline and passes an `AbortSignal` in `HttpRequest.signal` (a `fetch`
transport hands it on; the call rejects at the deadline either way; the engine aborts it with its
timeout error, and the built-in transport fails with that text, while a signal a caller added
aborting, as the MCP server's call deadline does, is "Request aborted by its caller before it
finished", never a deadline that didn't fire), checks
`maxResponseBytes` on the body a transport returns, reads headers from a plain
object in any case, a `fetch` `Headers` or a `Map`, accepts any `ArrayBuffer` view
or `ArrayBuffer` as the body (by internal slot, so from any realm), and turns a
malformed response (no integer status 100–599, no headers object, no byte body)
or anything thrown into a `SmardNetworkError`.

**Engine option bounds.** The `RequestEngine` constructor (so `new SmardClient`)
checks every numeric option that is set and throws `SmardValidationError` for a
value out of range: `timeoutMs` an integer from `0` to `MAX_TIMEOUT_MS`,
`maxRetries` from `0` to `MAX_RETRIES`, `retryDelayMs` from `0` to
`MAX_RETRY_AFTER_MS` (30 000), `maxResponseBytes` a non-negative integer. `-1`, `NaN`, `1.5` or `Infinity` would otherwise silently
switch off the timeout or the size cap, or retry without bound. `undefined` keeps
the default, and `0` keeps its documented meaning. A `userAgent` must be a valid
header value (`headerValueProblem`: no C0 control character other than tab — so
no CR/LF — no DEL, nothing above U+00FF); the constructor rejects anything else
with `SmardValidationError`, whatever the transport, and the CLI's `--user-agent`
parser applies the same rule. Should Node's HTTP layer still refuse a header, the
default transport rejects with a `SmardNetworkError`, never a raw `TypeError`.

**Blank options.** Only `undefined` selects a default (`DEFAULT_BASE_URL`, the
`smard-cli` User-Agent). An explicit blank `baseUrl` or `userAgent`, or a
`baseUrl` with surrounding whitespace, throws `SmardValidationError` — the same
values the CLI's `--base-url` / `--user-agent` reject — instead of silently meaning
production, the default User-Agent or a different path on a mirror.

**Error types.** [`errors.ts`](packages/client/src/errors.ts): `SmardApiError` (non-2xx,
carries `status`/`detail`/`url`/`body`), `SmardNetworkError` (transport
failure/timeout), `SmardResponseTooLargeError` (size-cap breach, a subclass of
`SmardNetworkError`), `SmardParseError` (bad JSON) and `SmardValidationError` (an
input the library rejects before any request), all extending `SmardError`. The
CLI maps a `404` to exit code `4`, every other error to `1` — a
`SmardValidationError` included, which is the CLI's usage exit code.
Whatever a transport throws (a `TypeError` from `fetch`, an `AbortError`, a string,
the default transport's refused connection or DNS failure) and the engine's own deadline
reach the caller as a `SmardNetworkError` that names the request, `<METHOD> <url>
failed: <reason>` (userinfo redacted), with the original as `cause`; the size cap, from
either side, reads the same way and stays a `SmardResponseTooLargeError`.
The base URL lives in a real `#private` field of the engine, so `console.log`,
`util.inspect` and `JSON.stringify` of a client never show its password, and the
engine scrubs the base URL's userinfo (raw and percent-decoded) from error bodies,
details, transport error text, the Content-Type or charset label a parse error quotes, and
the `cause` chain
(`apps/cli/test/conformance-p2-library-redaction.test.ts`) — and with it the forms a server
echoes it back in (`echoedCredentialForms`, exported): the `Authorization: Basic` value,
the decoded `user:password`, and the password alone from 4 characters on (for a userinfo
without a password, `https://TOKEN@host`, the user name is the secret: `TOKEN:`, its Basic
value and the token itself)
(`redactSecrets`, exported), each also percent-encoded as in a URL. The userinfo is taken as
typed and as WHATWG sends it in the request URL. An error's `detail` is decoded text and is
scrubbed again after `JSON.parse`, before it is cleaned and cut: a JSON escape (`\"`, `\u00e4`,
PHP's `\/`) hid the echo from the scrub of the body as sent, and the cleaning would have turned a
password's TAB or control character into a form no exact string matches. `SmardApiError.body`
stays the body as sent, scrubbed, unless it is JSON with an escape whose decoded text still holds
an echoed form: then it is that JSON written again (`JSON.stringify`, other escapes, no
insignificant whitespace) with the forms replaced by `***`, and `""` for one nested too deeply to
write again (`scrubBody`). The CLI replaces the Basic value and the pair on stdout and
stderr, the bare password on stderr only (on stdout a short password may well occur in
the data).

**Error classes and messages.** Every rejected input is a `SmardValidationError`,
never a raw `TypeError`: a non-function `transport` or `sleep` fails in the
constructor, `null` options count as none, a `.`/`..` path segment in direct engine
use is a validation error too. Echoed values, server text (an API `detail`) and the URL a
message names (the request URL, the default transport's refused URL) are
cut at `MAX_MESSAGE_VALUE_LENGTH` (500) characters with `cutForMessage`, never inside a
surrogate pair (`cutText`), so the message stays well-formed; `SmardApiError.body` keeps
the full text. Server text in a message (a `detail`, a transport's error text, a Content-Type or
charset label) is cleaned by `sanitizeServerText` (engine.ts): it reads at most the first 16 384
characters, drops whole terminal escape sequences (CSI, OSC and the other control strings), then
the remaining C0/C1 controls, DEL and every format character (Cf: bidi controls, zero-width
characters), and folds whitespace runs into one space — each step a linear regex replace, so a
hostile error body costs neither seconds nor the heap. The repair of lone surrogate escapes and
the quoting of declared big integers (`scanNumbers`) build their text with `TextBuilder`
(errors.ts), not one `+=` per piece.
`apps/cli/test/conformance-p8-p9-p13-responses-and-errors.test.ts` holds the shared checks
for the declared charset (P8), 2xx bodies without the documented shape (P9) and
wrong-typed input (P13).

**Repeated options.** Every single-value option (`--base-url`, `--timeout`,
`--user-agent`, `--max-retries`, `--max-response-bytes`, `filters --group`) is
wrapped in `once()` (`shared.ts`): commander keeps the last of a repeated option
and drops the others without a word, so a repeat is a usage error naming the flag.

**Input validation.** A rule about what a request may contain belongs in the
library, in [`validate.ts`](packages/client/src/validate.ts) or next to the option it
guards, as an exported `…Problem(value)` function that returns the reason a value
is invalid (or `undefined`). The library enforces it with `assertValid(name,
value, problem)`, which throws `SmardValidationError` with the message
`Invalid <name>: <reason>` before any request (methods that return a promise
reject; constructors throw). The CLI's parsers call the same functions and turn
the reason into a usage error rather than keeping a copy. Tests check this with
the `parity()` helper in `apps/cli/test/helpers.ts`, which sends one input through `run()`
and through the library on one recording mock transport.

**FILTERS / RegionValues / ResolutionValues / FilterGroupValues.** The exported
catalogue and const value arrays — used for the `filters`/`regions`/`resolutions`
listing commands and as `Region`/`Resolution`/`FilterGroup` union types.
`filtersByGroup(group?)` selects one group of `FILTERS` and rejects a group not in
`FilterGroupValues` (`SmardValidationError`); the `filters` command calls it. `FILTERS` is not
exhaustive: the API accepts any integer filter id.

**Validation boundary.** The library owns the input rules
([`validate.ts`](packages/client/src/validate.ts)): `SmardClient` rejects a filter or
timestamp that is not a non-negative safe integer, a region outside
`RegionValues` and a resolution outside `ResolutionValues` with a
`SmardValidationError` before any request. The CLI only turns the argv strings
into values (plain ASCII digits for a number) and calls the same rules, so the
CLI and the library reject the same inputs with the same message. Every path
argument is also escaped, and the engine's `buildUrl` refuses a `.`/`..` segment.

**Typed pass-through.** Response types (`SeriesResult`, `TableResult`) are a
convenience typing over the documented shape, not a runtime guarantee. The one
exception is `timestamps()`, which checks that the body is a JSON object whose
`timestamps` is an array **and that every element is a safe integer** (else throws
`SmardParseError` — `null`, an array, `{}` or `timestamps: null` are not "no data",
which SMARD reports as a 404). The
element-type check is a security boundary: `latest()` interpolates a chosen
element into the path of a follow-up `series()` request, so a hostile or MITM'd
origin's string element (e.g. `"1/../evil"`) is refused before it gets there
(`series()` escapes every argument as well).

## The log on stderr

Every diagnostic line on stderr is a log record (`apps/cli/src/cli/log.ts`): a timestamp, a level
(`ERROR`, `WARN`, `INFO`) and a topic, `smard.<area>`. `--log-format text` (the default)
writes it log4j style, `<ISO 8601 UTC> <LEVEL padded to 5> [<topic>] <message>`;
`--log-format jsonl` writes one JSON object per line with exactly `ts`, `level`, `topic`
and `msg`. A record is always one line: `formatLogRecord` runs `escapeForRecord` over
the message (text) or the whole JSON object (jsonl), which writes CR and LF as `\r`/`\n`,
every other C0 control but TAB, DEL and C1 as `\u00XX`, and U+2028, U+2029 and the bidi
controls as `\uXXXX`, so no text that reaches a record, by whatever path, can split it,
forge another one or steer the terminal. Before that a lone surrogate (half a
character, which jq rejects, stopping the whole stream) becomes U+FFFD (`toWellFormed`),
and a message longer than `MAX_RECORD_MESSAGE` (4000 characters, exported) is cut at a
code point and ends in `… (N more characters)`. The areas are `cli` (usage errors, commander's messages, unexpected errors, the
library's validation errors), `api` (the API's answers: an HTTP error status, and a
malformed answer — a `SmardParseError`: bad JSON, an unknown charset, a 2xx body without
the documented shape, an index element that is no timestamp), `http` (the connection, the cleartext warning) and `output` (a failed or cut-short write to stdout, and
an answer it can't print — an `OutputError` from `renderJson`, exit 1, naming the cause:
"nested too deeply" for a stack overflow, "too large" for a text past V8's longest string
(2^29 − 24 characters); "try --compact" is added only when the compact form of that very
answer prints, probed, since whether compact output survives deep nesting depends on the Node
version and the machine's stack. `holdsHugeString`, which picks the compact path, walks the
answer iteratively without an allocation per value. `escapeControlChars` writes DEL, C1 and
the bidi controls as `\uXXXX`; it measures the escaped length first (past V8's longest string
the answer is "too large to print (N characters once its control characters are escaped)") and
builds the text in 64 Ki chunks, so an answer of DEL characters prints within memory; smard
writes no files, so there is no `-o`). Code logs through `logOf(deps)` and never writes diagnostics with `io.err`
directly. `run()` builds the logger from argv before commander parses it
(`logFormatFromArgv`, which skips the value of the program's value options such as
`--user-agent` and takes the first `--log-format`, as `once()` does; used only for the
records of a parse error; a `preAction` hook then sets the format commander parsed, so
an option's value that looks like `--log-format` never switches it), so commander's
own usage errors are records too: its `error: …` an ERROR of `cli` (a `(Did you mean
…?)` line joined to it), the help it shows after one an INFO record per line, and `help`
for an unknown command an ERROR "missing command: `smard <subcommand>`" before that
help, so every failed run has an ERROR record (`writeCommanderErr`). The log is built
with the run's redaction (`withRedactedOutput`),
which replaces a secret in the message only, before it is escaped: the frame is never
touched, and a secret is kept out of the log in either format. `CliDeps.now` makes the timestamps testable. stdout
carries data only, and a record waits for it: the default `io.err` (`stderrAfterStdout`)
holds a record while stdout still has data queued and writes it, in order, once that is
out, so with `2>&1 |` and a slow reader a record never lands inside the JSON. A failed
write to stdout other than a closed pipe
(`handleOutputErrors`, in the bin shim, outside `run()`) is an ERROR record of
`smard.output` (`Could not write to stdout: …`) — also a write cut short when stdout is a
regular file (`> out.json` under a file-size limit or on a full disk: EFBIG, ENOSPC), which
`stdoutWriter` (`io.ts`) writes with `writeAll` and reports as stdout's `error`, where Node's
stream ignored the short count and exited 0 —, in the format argv asks for and redacted
like the run's log (`processLogger`). So are Node's own process warnings
(`installWarningLog`, also installed by the shim): a WARN record of `smard.cli`,
`(node) <name>: <message>`, instead of Node's plain `(node:PID) Warning: …` line (e.g.
with `NODE_TLS_REJECT_UNAUTHORIZED=0`). Conformance test P23 checks all
of this, and its body is shared across the *-cli repos.

## Testing

```bash
npm test          # builds, then runs `node --test` over each workspace's dist/test
npm run coverage  # the same tests in one run, with a coverage report
node --test apps/cli/dist/test/cli.test.js   # one file, after a build
```

The client's tests are in `packages/client/test/` (`query`, `http`, `engine`, `client`),
everything that drives the CLI is in `apps/cli/test/`.

- **`query.test.ts`** — query-string serialisation.
- **`http.test.ts`** — the default transport against a real loopback `http.createServer`.
- **`engine.test.ts`** — URL building, JSON decoding, error mapping, 429/503 retry — mocked transport.
- **`client.test.ts`** — every method's URL mapping, including the `latest` index→data flow — mocked transport.
- **`types.test.ts`** — a consumer compiled by `tsc` with `exactOptionalPropertyTypes` can pass
  `undefined` for any option (starts a process, 30 s), and `undefined` means the default.
- **`cli.test.ts`** — end-to-end command parsing, validation and exit codes — mocked client.
- **`validate.test.ts`** — `assertValid`, the `SmardValidationError` exit-code mapping and the `parity()` helper.
- **`io.test.ts`** — `handleOutputErrors` and `stderrAfterStdout` on fake streams: the
  pipe cases, a stdout write error as an ERROR record of `smard.output`, and a record
  held behind stdout's backlog.
- **`output.test.ts`** — the renderer (`output.ts`): an answer too deep or too large to
  print is an ERROR record of `smard.output` naming the cause, with "try --compact" only
  where `--compact` prints it (probed on the runtime); `--compact`
  takes V8's fast path unless the answer holds a string or key of 64 Mi characters or more
  (on Node 26 the fast path aborts on a ~250 MB string, but only it prints very deep nesting).
- **`log.test.ts`** — the record helpers of `apps/cli/src/cli/log.ts` on their own
  (`escapeForRecord`, `formatLogRecord`, `installWarningLog`); the CLI-level checks are
  P23's.
- **`conformance-p*.test.ts`** — the checks shared across the `*-cli` repos (fix plan of
  2026-10-06; only the adapter block at the top differs per repo): P1 CLI output redaction,
  P2 library redaction, P4/P19 base-URL validation (the P19 case is skipped: smard reads no
  environment variable), P5 the engine-enforced transport contract, P6 the retry policy, P7
  closed pipes (spawns the built bin), P8/P9/P13 charset, response shapes and validation
  errors, P20 the stderr warning for a plain-`http:` base URL, P23 the log on stderr (its
  body takes the usage-error exit code from the adapter's `USAGE_EXIT`, `1` here), P24 the
  input corpus (no text filter, so `textInputs` is empty; the filter, region, resolution and
  timestamp path segments are refused alike by the CLI and the library), P25 the response
  corpus (a data file's value: a number JSON can't carry exactly or an empty answer is an
  error, exit 1; a subnormal that prints changed too; the error names the request), P27 big
  and odd answers (a large flat answer and one of DEL characters print within a small heap,
  or are "too large" past V8's longest string; an answer in two million one-byte chunks is read
  within a small heap; a lone surrogate or invalid bytes become U+FFFD with a `WARN` record of
  `smard.api`), P26 output integrity (stdout redirected to a file and
  cut short is an `ERROR` record of `smard.output`, exit 1; its `-o` tests are skipped,
  `HAS_OUTPUT_OPTION = false`: smard writes no files), and from the security audit of
  2026-10-27: P28 hostile error answers (a long zero run in a number, unterminated
  control-string introducers, a 16 MB error message and millions of lone surrogate escapes are
  handled in linear time and a small heap; a credential echoed with JSON escapes or in a
  redirect's Location is scrubbed; `quotedBody` is undefined, as smard quotes no server value,
  and `REDIRECT_ERROR` is `HTTP 302`, as it follows none), P29 base-URL credentials (a token
  userinfo scrubbed, a backslash or a repaired scheme refused, requests to the parsed host,
  linear stdout redaction), P30 output links (all skipped: no `-o`) and P31 the release
  pipeline (`release.yml`'s three jobs, the SBOM tool locked in `tools/sbom/`).

## Continuous integration

GitHub Actions workflows under `.github/workflows/`:

- **ci.yml** — type-check, build and test on Node 22/24/26 for every push and PR; then pack each
  published app (the CLI and the MCP server), check the pack left nothing behind, install it
  globally with the registry out of reach and run its bins; its `interop` job runs the MCP
  server against the official client.
- **images.yml** — build, smoke-test and scan both container images on every push and weekly
  (see [Container image](#container-image)).
- **release.yml** — on a `v*` tag (made by `npm run bump`), three jobs, so no third-party code
  shares a job with the tarball or the write token: `pack` (contents: read) verifies the tag
  matches `apps/cli/package.json`, writes the changelog, tests, runs
  `npm pack --workspace apps/cli` and records the sha256 of the tarball and the notes as job
  outputs; `sbom` (contents: read) writes the two CycloneDX SBOMs (scoped to the `apps/cli`
  workspace) with the tool locked in `tools/sbom/` (`npm ci --ignore-scripts --prefix
  tools/sbom`, never `npx`); `release`, the only job with `contents: write`, checks the
  downloaded files against those digests and runs nothing but `gh release create`. To update
  the SBOM tool, change its version in `tools/sbom/package.json` and run
  `npm install --package-lock-only --ignore-scripts` there; don't chain that install into an
  npm script (the `tools/docs` rule). The release also carries both image archives, their
  SBOMs, `SHA256SUMS` and signed provenance (see [Container image](#container-image)).
- **publish.yml** — manual dispatch from the release tag (`gh workflow run publish.yml --ref vX.Y.Z`; the version is the tag's): publishes the release's own files, both tarballs to npm via OIDC **Trusted
  Publishing** (no stored `NPM_TOKEN`) with provenance and both images to ghcr.io, each checked
  first against the immutable release and the provenance `release.yml` signed.
- **docs.yml** — build the project website (`site/`, English and German) with the TypeDoc API docs
  under `/api/`, and deploy both to GitHub Pages on each `v*` tag.
  TypeDoc runs from the isolated, lockfile-pinned `tools/docs/` toolchain because it
  needs the TypeScript 6 compiler API, which TypeScript 7 no longer ships; locally,
  run `npm ci --prefix tools/docs` once before `npm run docs`.

## MCP server (apps/mcp)

`apps/mcp` is the second published app, `@maschinenlesbar.org/smard-mcp` (bin
`smard-mcp`), released in lockstep with the CLI: `npm run bump` bumps every
published app under `apps/` together, one version, one tag. Its npm README is the root
`MCP.md` (prepack packs `<APP>.md` for an app that has one).

| Module | Role |
|---|---|
| `packages/client/src/operations.ts` | The skills' use cases as library functions (getGenerationMix, getPrices, getSeries, listSeries, listWindows), with their traps built in. A `SeriesReader` reads a series' index once and each window file once. The newest settled point is the last non-null one of the newest window (or the window before, when the newest has just begun), never the null tail. Periods are named in the Berlin calendar (`periodLabel`, `berlinTime`; `parseTime` reads a date, month, year, Berlin time, instant or today/yesterday/tomorrow), since a day starts at 23:00Z the day before. The mix reads the eleven sources and pumped storage from one index (Wind Onshore's: the sources of a region and resolution share their windows; a source reads its own only when a window of the shared one is a 404 for it) and a window each, two at a time, aligns them on the newest period all have (the late source named in `behind`; one more than two periods behind, `stalled`, has stopped publishing and is missing at the others' newest period instead of holding them back), leaves out a source SMARD has no series of for the region (a 404 for its index: TransnetBW has no lignite and no offshore wind; named in `absent`, a window it lacks is `missing`), reads a year or month named in `at` at that resolution when none is given (a finer one reads the period's first, with a note), answers an `at` after the newest file as not published yet, naming the period asked (`nextPeriod` checks that the point found holds `at`), leaves nuclear out of a period that starts after 15 April 2023 (decided by the period read, so `at` 2023-06 at resolution year counts it like 2023; Austria, Luxembourg and their control areas have none to read or leave out) and pumped storage out of the total. Prices read every zone with region DE-LU: the current slot is the newest at or before now whose period holds now (from the previous window on a Sunday night; none for a zone whose new week isn't listed yet just after Monday midnight), the day's low, high (the first of equal slots, `slotsAtPrice` counting them) and average with their times, zones ranked at one slot all have or on the day averages; a day without prices is "not published yet" only from today on, else the zone's series begins later (its first window named) or SMARD's file has none; `quarterhour` by default. `getSeries` stitches the windows of a range, de-duplicates on the timestamp, cuts the unpublished tail (the nulls after SMARD's newest value; nulls at the end of a past range are gaps) and drops or keeps gaps (never 0), keys sub-day rows by the UTC instant and longer ones by the Berlin period, and reads at most `maxWindows` files (`incomplete.nextFrom` says where to go on); it names the files read with the `meta_data` SMARD states. Series and zone names (Netzlast, pv, Frankreich, DK1 …) resolve to ids (text without a letter that isn't a whole id, `-1` or `#2`, is refused; a name is found as a whole word, a part of a name or word, or by words from several of its names in any order: "Prognose Solar" is 125, the shortest-named of the series that have them all); several fits are `ambiguous` with candidates. A 404 is an empty answer saying what was asked (price series: region DE-LU), once SMARD has answered a request of the call; before that the grid load's index (410, DE, hour), which SMARD always has, is asked once, and a 404 for it too is an error (`SmardApiError` 404: the base URL reaches no SMARD), never "no data". Public API of both packages. |
| `packages/log` | The log records (text/jsonl), shared by both apps; `createLogger({ program })`. |
| `src/mcp/tools.ts` | This repo's: the five tools (flat input schemas with limits, no root combinators; one object output schema each; descriptions under 2000 characters), the instructions, the licence (CC BY 4.0 with SMARD's credit "Bundesnetzagentur \| SMARD.de" and the no-warranty note), the hints the server's messages give. |
| `src/mcp/api.ts` | This repo's: how the kit reaches the client (`SmardClient` as `Client`, `SmardError` as `ClientError`, `SmardNetworkError` as `NetworkError`, `apiBase`). `apiBase` is the base URL plus `/app`, so a result's `source` is the files read: `chart_data/410/DE/410_DE_hour_{…}.json`, for the mix and several zones `chart_data/{1223,…}/DE/{id}_DE_day_<window>.json`, for listWindows the index; an empty getSeries or listWindows answer the index of the series the name resolved to, one made without a request (a name none or several series fit) the catalogue `https://smard.api.bund.dev/`. This client is built without credentials, so it exports no `CHECK_CLIENT_OPTIONS`: `config.ts` builds one at start to check `--base-url` and `--user-agent`, so a value the client's constructor refuses is a usage error (exit 2), never a crash. |
| `src/mcp/server.ts` | The McpServer factory, the tool types, `callTool`: deadline (`--call-timeout`, after which a tool has a moment to answer with the part it has read) plus the client's cancellation, cleaned (a text over 2000 characters cut with a mark and `truncated`; a tool that passes long text on purpose allows more with `maxFieldLength`) and fitted answers, `source` naming another origin a redirect fetched the answer from (the limiter notes each hop; never here, since this client follows no redirects), failures as `isError` results (an upstream answer over the 16 MiB read limit says that narrower options don't help, not the result cap's `SIZE_HINT`). |
| `src/mcp/result.ts` | `cleanStrings` (control, bidi, zero-width, tag and other invisible characters dropped in values and keys, an emoji's joiners kept), `fitResult` (answers fitted under `--max-result-chars`: the page's entries dropped first, then long texts cut further, then other lists' entries, which `reason` names; `nextOffset` only for a page that lost entries; a list keeps its first entry, `notes` stay whole, and so do the lists or objects a tool names in `keepWhole` (a snapshot or a dictionary, of which a part would be wrong data; not the page); a tool error when that is not enough, naming the kept ones). |
| `src/mcp/limiter.ts` | One per process around the upstream transport: 2 in flight, 120 a minute, a pause of at most 30 s on 429 for the origin that sent it, a bounded queue; a request they would hold past its deadline refused at once. |
| `src/mcp/http.ts` | node:http adapter for the SDK's `createMcpHandler`: POST /mcp, /healthz, Host and Origin checks (the SDK does neither) and CORS for an allowed origin, 1 MiB body, 8 requests at once, timeouts. |
| `src/mcp/stdio.ts` | stdio that answers the requests it has read when stdin ends, and a line that isn't JSON-RPC with an error (-32700, -32600) and a WARN record. |
| `src/mcp/config.ts`, `run.ts`, `index.ts` | Options (`node:util` parseArgs), argv -> exit code, the bin (console into log records, SIGINT/SIGTERM, stdin's end). `--max-pages` is getSeries' window cap. |
| `src/mcp/credentials.ts`, `auth.ts` | The credentials hook (api.ts's `findCredentials`; this API needs none) and the secrets redacted from results and records (`Secrets`: a value under 16 characters only as a whole occurrence, not inside a run of letters and digits of any script; a longer one, a token, wherever it stands); the HTTP bearer token of `--auth-token-file` (read once at start: no link, owned by the server's user, mode 600, one token of at least 32 characters, a regular file opened non-blocking, so a FIFO is refused at once instead of blocking the start). |

The protocol is the SDK's: `@modelcontextprotocol/server` 2.5.0, bundled with its core, zod and `@opentelemetry/api` (telemetry stays off)
(prepack). It serves the 2026-07-28 revision and the 2025 handshake (2025-11-25, 2025-06-18)
statelessly, on stdio (`serveStdio`) and HTTP. The SDK bundles AJV 8.18 into its own code to
validate tool arguments against the input schemas; an SBOM doesn't list that copy.

Accepted SDK behaviour on stdio: a client that sends `notifications/initialized` and a request
before the answer to its `initialize` (the MCP lifecycle says it must wait) gets its answers
late, at the next event on the connection, because `serveStdio` decides the protocol era from
the opening exchange. Real clients wait, so nothing is worked around here.

SMARD's answers carry no text but the files' `meta_data`: every string in a result is the
server's own except `files[].version`/`created` of getSeries, which the shared result-shaping
test (M7) uses as its hostile-text path.

**The kit.** Everything in `apps/mcp` but `tools.ts`, `api.ts`, `test/helpers.ts`,
`test/tools.test.ts` and the conformance tests' adapter blocks, plus `packages/log`,
`apps/cli/src/cli/limits.ts`, `tools/image/` (but `smoke.json`), `tools/interop/` (but
`interop.json`), `tools/bump.mjs`, `tools/pack/` and the workflows `ci.yml`, `images.yml`,
`release.yml` and `publish.yml`, is the kit of `create-cli-template` (in the api-cli workspace),
the same in every repository with an MCP server: a fix lands there first and comes here with
`npm run sync-kit -- ../smard-cli` (run in create-cli-template; `--check` lists the
drift).

Tests (`apps/mcp/test`) run in-process over the SDK's InMemoryTransport with raw JSON-RPC (the kit's
`harness.ts`). The rules every server follows are the shared conformance tests `conformance-m1-…` to
`conformance-m12-…` (protocol and tool rules, HTTP, Host and Origin, stdio with the built bin,
config, limiter, result shaping, drain, call errors, MCP.md, credentials, the HTTP bearer token of
`--auth-token-file`: `auth.ts`, required where `api.ts` exports `HTTP_NEEDS_AUTH_TOKEN = true`, for
an API called with a personal account), each with an adapter block naming this repo's calls and mock
answers (this API needs no credentials, so the credentials tests are skipped); `tools.test.ts` holds
this server's own (the five tools, the traps). The mock API is the client's `test/fixtures.ts`
(`smardApi`, `smardAnswer`): answers recorded live on 2026-11-19 and cut down, the twelve generation
series of DE at day resolution (the 2026 window from 1 November; nuclear's last window, 2024), the
day-ahead prices of DE-LU (published to the 19th), France and Austria (to the 20th) at quarterhour
and DE-LU at hour, and the grid load at hour over two weeks; every other path is a 404. A window is
stored as `[first point, step, values]`. The stdio tests start the built bin (30 s each).
`tools/interop/` checks the built server against the official client 2.5.0 (stdio and HTTP; legacy,
auto and pinned 2026-07-28) in ci.yml's `interop` job; it has its own lockfile and is never
installed by the workspace, release or publish runs; the calls it makes and the mock's answers (the
same recorded answers) are in `tools/interop/interop.json`.

## Container image

`tools/image/` builds both apps' images (Dockerfile targets `cli` and `mcp`) from their release
tarballs (`npm pack` output), never from source: `ADD` unpacks it onto distroless Node 24 (Debian 13, `nonroot`, uid 65532), so the image
holds exactly the files npm users get. The base, BuildKit, the test registry, skopeo (local runs
only), syft and grype are pinned in `pins.json`; bump them in the deps round. A Node or Debian
security fix reaches the image only through a new base digest, so it means a patch release.

| Script | What it does |
|---|---|
| `build.mjs` | Multi-arch OCI archive (amd64, arm64), reproducible: no provenance or SBOM attestation, timestamps from `SOURCE_DATE_EPOCH` (default: the HEAD commit's time). Two builds give the same index digest; compare index digests, not files. |
| `push.mjs` | Copies the archive to a registry with skopeo (`--all --preserve-digests`) and checks the digest the registry serves. Used for the local test registry and for ghcr.io. |
| `smoke.mjs` | First checks the image as it ships: its configured user, and the process's uid and gid without `--user`, must be 65532 (the Dockerfile's own `USER 65532:65532`, which holds even on a base without that user). Then runs it read-only, without capabilities, as an arbitrary uid: `--version`, `--help`, a network error, one request to a mock upstream (`smoke.json`: `timestamps 410 DE hour` against the recorded index), and `docker stop`, which must end a waiting call with 143 in under 5 s. |
| `sbom.mjs` | One CycloneDX SBOM per platform with syft, and with `--gate true` grype over them: a fixable high or critical finding fails. Accepted findings go into `.grype.yaml` with a reason. CI only. |

Locally (colima; the scripts never read your docker config, so no credential helper is asked;
on macOS port 5000 is often taken by the AirPlay receiver, hence 5055):

```bash
export DOCKER_HOST=unix://$HOME/.colima/default/docker.sock
npm pack --workspace apps/cli --pack-destination dist-artifacts
node tools/image/build.mjs --app cli --tarball dist-artifacts/<tarball>.tgz --out dist-artifacts/cli.oci.tar
docker run -d -p 127.0.0.1:5055:5000 <registry pin from pins.json>
node tools/image/push.mjs --archive dist-artifacts/cli.oci.tar --to 127.0.0.1:5055/smard-cli:dev
node tools/image/smoke.mjs --app cli --image 127.0.0.1:5055/smard-cli@<index digest>
```

In CI: `images.yml` does all of it on every push and weekly, with the arm64 image smoke-tested on
an arm64 runner and the vulnerability gate. In `release.yml` the job `image` builds from the
checked tarball and records the archive's digest, `image-sbom` makes the SBOMs (no gate: the
scanner's database changes daily), `attest` signs build provenance for the tarball, the archive
and the image index, and the release attaches the archive, the image SBOMs and `SHA256SUMS`.
`publish.yml` publishes the release's own files: both tarballs to npm and both archives to
`ghcr.io/maschinenlesbar-org/smard-cli` and `…/smard-mcp` (with the run's `GITHUB_TOKEN`), each checked
first against the immutable release (`gh release verify-asset`) and the provenance `release.yml`
signed for that tag (`gh attestation verify`).
`apps/cli/test/conformance-p32-image-pipeline.test.ts` (shared) pins these rules.

As PID 1 the bin shim listens for SIGINT, SIGTERM and SIGHUP (`exitOnSignalsAsPid1`): without
a listener the kernel drops them, and `docker stop` would wait 10 s and kill. In a container
the CLI reads the cgroup limits (`limits.ts`): under a memory limit the default
`--max-response-bytes` is an eighth of it, under a pids limit below 12 it refuses before any
request, and a leading program name (`docker run <image> smard regions`) is dropped.

## Website

The project website — <https://maschinenlesbar.org/smard-cli/> in English and
<https://maschinenlesbar.org/smard-cli/de/> in German — is built from `site/` with
[Jekyll](https://jekyllrb.com/), [banira](https://sebs.github.io/banira/) web components and
[Fylgja](https://fylgja.dev/) CSS, and deployed by `docs.yml` together with the TypeDoc API
reference under `/api/`. Its content comes from this repository: the README intro and quick
start, the command tree of the built CLI (`site/scripts/cli-reference.mjs`), `Usage.md`,
`GLOSSARY.md` and its German version `GLOSSARY.de.md`, the skills, and the skill examples in
`EXAMPLE.md` and `EXAMPLE.de.md`. The only repo-specific files are `site/_config.yml` (which
also says where the published manifest and the built program are: `manifest:
apps/cli/package.json`, `program: apps/cli/dist/src/cli/program.js`) and
`site/_data/project.yml` (the German intro and the access requirements); the rest of `site/` is
identical in every maschinenlesbar.org CLI, so change it in all of them together. When the
README intro changes, update the German intro in `site/_data/project.yml`.

The build also writes `sitemap.xml`: every page in both languages, and `/api/`. Crawlers
find it through `robots.txt` at the root of maschinenlesbar.org, which only the
organisation website can serve; its `site/_data/sites.yml` lists every site's sitemap, so a
new CLI gets a line there.

Every page carries a description and Open Graph tags for link previews, and the home
pages schema.org JSON-LD (`SoftwareApplication`); the preview image and the icons are the
organisation website's. `site/404.html` is this site's not-found page, in both languages.

```bash
npm run build                        # the CLI, for the command reference
cd site && npm ci && bundle install  # once (Node >= 22.12, Ruby 3.4, Bundler)
npm run serve                        # http://127.0.0.1:4000/smard-cli/
```

## License

Licensed under **[AGPL-3.0-or-later](LICENSE)** — see
**[LICENSING.md](LICENSING.md)**. This project does **not** accept external code
contributions; see **[CONTRIBUTING.md](CONTRIBUTING.md)**.
