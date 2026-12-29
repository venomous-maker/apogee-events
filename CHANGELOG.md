# Changelog

Every release of apogee-events, newest first. Each is a `vX.Y.Z` tag with a GitHub
release carrying its section; the `grav` line in `grav.toml` says which
compiler versions it builds with.

## Unreleased

## 0.3.1 (2026-12-29)

- Needs grav 1.25.0 or later, and the new releases of the packages it depends on.

## 0.3.0 (2026-12-29)

### Requirements

- Needs grav 1.24.0 or later, for variadic methods.

### Added

- `fake("app.OrderShipped", "user.login")`: the names written out, beside the array form.
- `bench/events.grav`: benchmarks.

### Changed

- `matches()` compares names without making copies, and `fire()` makes no list when nothing
  matches (about 1.2 times as fast then).

### Fixed

- `transaction()` held the events of every thread, so while one request was in a
  transaction, another's events waited for it, and were lost when it rolled back. It now
  holds its own thread's only.
- A nested `transaction()` that throws, and is caught, drops its own events; the outer one
  used to dispatch them.
- `*.created` matches `post.created.created`: a pattern's last part was looked for at its
  first place in the name only.

## 0.2.1 (2026-12-09)

- Needs grav 1.15.0 or later: with 1.14, the standard library's `Pool` and
  `Locale` hid names of the packages' own.
- The library imports what it uses from other packages by name
  (`import { A, B } from "pkg"`), so a name a dependency adds in a later
  release cannot change what this package means (`grav lint`'s
  `explicit-imports`). Some checks read more plainly (`xs.isEmpty()`).
- README: code examples are coloured on GitHub.
- Dependencies moved to their new releases: apogee-container 0.2.1.

## 0.2.0 (2026-11-20)

### Requirements

- Needs grav 1.9.0 or later, and uses the 0.2.0 releases of the packages it
  depends on.

## 0.1.0 (2026-11-19)

The first tagged release. Needs grav 1.7.0 or newer.

Events for [Apogee](https://github.com/venomous-maker): something happened; whoever cares is told. Typed listeners, listener classes built by the container, subscribers, discovery, named events with wildcards, priorities, stoppable events, dispatch held until a transaction commits, queued listeners, async dispatch, and a fake for tests.
