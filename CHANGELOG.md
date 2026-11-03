# Changelog

All notable changes to session-nv are recorded here. The format is
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
package follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
with the pre-1.0 rule that a breaking change bumps the MINOR number.

## 0.1.0 — 2026-11-03

### Changed

- Error propagation reads `!`, the escape and record-tag dispatch are `match` expressions, and the private searches (`pair_index`, the eviction scan) use an optional rather than `-1`; no public signature or behaviour changes.

This release requires novo 0.23.0 or later.

## 0.1.0 — 2026-10-11

The bodies land.  Every signature, every effect row and every doc
comment is the one 0.0.1 published, `stability` moves from `draft` to
`"experimental"`, and `novo test` is green: the 66 tests of the five
suites 0.0.1 shipped, and 38 more.

### Added

- `tests/session_edge_tests.nv` — the answers the five suites leave
  out: the payload's escape grammar driven with payloads written by
  hand, both deadlines past the end of the calendar, the client-side
  cookie read and refused on its own, a backend that fails declared in
  the test as `impl SessStore[] for Faulty`, and the file store's
  branches reached through a directory of files.

### Known

- Coverage under `src/` is 97.8% of the instrumented lines, 658 of
  673.  The other 15 are excused by `cov: skip` markers, each naming
  its reason: one arm of a split that answers at least one line for any
  text; seven branches of the client-side cookie that only the module's
  own cipher can reach; three refusals that are the operating system's
  generator answering nothing and a byte count `uuid.from_bytes` cannot
  be given; two faults of `sessmw.load` that `read_id` cannot answer
  without meaning "no session"; and two of the file store, an eviction
  with no victim and the exhaustiveness arm of `arith.between`.
- `tests/session_edge_tests.nv` writes scratch directories under
  `/tmp/session-nv-edge-*`, one per file-store test and emptied before
  each run.  Two of its cases set a record file to `0o444` and `0o000`
  to reach a read that still succeeds and a write that does not, which
  only bites an unprivileged process: the pair stands behind a guard
  that returns where it does not, and that guard is what a runner
  running as root would need to replace with markers.
- No `tests/embedded_probe.nv`, unchanged from 0.0.1: this is a `host`
  package.

### Design notes

The client-side cookie's seal is HMAC-SHA256 in counter mode under an
HMAC tag, with the cookie's name inside the MAC.  It is not a standard
AEAD, and what the choice buys is a seal that needs no store and no
second primitive; what it does not buy is a nonce-misuse guarantee,
which is why the nonce comes from the key, the name and the plaintext
rather than from a generator.

A load writes a row for a session with nothing in it only where the
options ask with `create_eagerly`.  The default is a record when the
handler writes to the session, because eager creation costs a row per
crawler, and a crawler is a request that had no session to keep.

The middleware never calls `sess_touch`: a save writes the whole
record, so the idle timeout is refreshed by the write a changed session
was going to make anyway.  A caller whose store touches in one command
calls it directly.

## 0.0.3 — 2026-09-28

The dependency ranges move to the dependencies' current releases.  A
pre-1.0 caret range admits only the release it names, so the old
ranges held this package on interface releases, and a program could
not take this package beside those packages' current releases.  No
signature in this package changed.

- cookie-nv: `^0.0.1` to `^0.1.0`.
- calendar-nv: `^0.0.2` to `^0.2.0`.

## 0.0.2 — 2026-09-15

README rewritten to the package README style guide (docs/writing-a-readme.md); no change to the interface.

## 0.0.1 — 2026-09-12

The **interface**: every signature and every effect row, and no bodies.
`stability = "draft"`, and the release is recorded `implemented = false`.

### Added

- `sessstore` — `SessStore[e]`, the store trait with an effect
  parameter, and the reason the whole package holds together: a memory
  store costs `[mutate]`, a file store costs `[fs]`, and the middleware
  costs whichever one the caller mounted.  `SessMemory` with a capacity
  and an eviction count; `SessFiles` whose constructor touches no
  filesystem; and `SessRemote`, the shape a network store takes as a
  value, declared without depending on a client.
- `sess` — `Sess`, `SessRecord`, `SessPolicy` and `SessChange`, all
  `[]`.  Change tracking so a read does not become a write; two
  timeouts rather than one, with `expiry_reason` naming which ended a
  session; `rotate` carrying the old identifier so the old record can
  be deleted; and flash messages where `take_flash` empties and
  `peek_flash` does not.
- `sesscookie` — the cookie half over cookie-nv: `__Host-` attributes
  by default, the identifier and client-side kinds, key rotation as a
  list with `verified_by` naming which key matched, and
  `write_client`'s refusal of a session past the browser's 4096-byte
  ceiling with both numbers in the fault.
- `sessid` — `SessId`, minted from the operating system's generator at
  `[fs, rand]` and compared in constant time.  `parse` refuses
  everything outside the alphabet before a store or a file name is
  built from it; `entropy_bits` says 122 for a UUID and 256 for the
  wide form.
- `sessmw` — `load` and `save`, both effect-polymorphic over the store;
  `sign_in`, which rotates and saves in one call; `sign_out`;
  `sweep` for a caller's own scheduler; and `load_faults`, so an
  unsealed cookie is counted rather than hidden.
- `sesserr` — `SessFault`, with `means_no_session` as the predicate
  that turns a bad cookie into a sign-in page rather than a 500.
- `tests/` — 66 API tests against the signatures, red until the bodies
  land.  Two of them declare different effect rows over the same trait
  calls, which is the compiler asserting the store design.

### Known

- Every body is `todo()`.  `novo test` is red, `novo pkg build` is
  green, and the shard rows that measure the design —
  `effect-budget`, `dep-layer`, `no-discharge-in-core` — pass.
- No `tests/embedded_probe.nv`: this is a `host` package, so it makes
  no device claim to check.
- No Redis or database store ships.  `SessRemote` is the shape one
  takes; writing one is about twenty lines against a client the
  deployment already has.

### Design notes

The store trait carries an effect parameter rather than declaring the
union of what every store might cost. The union, `[fs, net, mutate]`,
would make every application that mounts the memory store in a test
declare two effects for a store that touches neither, which turns the
row from a description into a ceiling. Three unrelated interfaces would
make swapping a store a rewrite instead.

The middleware is two functions because a wrapper of the form
`fn(handler) -> handler` has nowhere to put the session. Threading it
through a request field would mean editing the standard library's
`HttpRequest`. Holding it in a cell keyed by a request identifier would
give the session layer mutable global state with a lifetime nobody can
see. An explicit value makes the handler's signature say it takes a
session.

The novo-lang registry authenticates publishes with a bearer token
rather than a session, which is right for a command-line tool that has
no browser, no cookie jar and no redirect to come back from. The half
of the registry this package would fit is a person signing in on its
web pages, which has all three and has a privilege change at sign-in.
