# Changelog

All notable changes to orgo are recorded here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and orgo uses
[semantic versioning](https://semver.org/spec/v2.0.0.html). While orgo is on v0, a minor version can break
the API; breaking changes are listed under **Changed** or **Removed** and marked **Breaking**.

## [Unreleased]

## [v0.20.0] - 2026-12-18

### Added

- websocket: `Chan.AllowRecord(userID, name, id)`, optional: the events of a record (`SendObjectID`) also go to the
  subscribed users `Allow` refuses when it allows them, such as the issuer of an action log. It is asked outside the
  lock of the connections, once per user; without it nothing changes.

## [v0.19.1] - 2026-12-17

### Fixed

- go.mod: golang.org/x/net v0.65.0 and github.com/quic-go/quic-go v0.59.1, reached through gin, for GO-2026-6603,
  6610, 6611, 6612, 6617 (HTTP/2), 7051 (IDNA) and 5676 (HTTP/3 QPACK). Also x/crypto v0.61.0, x/sync, x/sys and
  x/text, which x/net requires.

## [v0.19.0] - 2026-11-24

### Added

- actions: the actions run by users (an install, a restart, a bulk change), recorded in the `action_logs` table
  with their issuer, request, tasks, progress and messages, and published (`repo.WithEvents`). `Action` runs its
  tasks in order, saving the log after each, in the caller's goroutine (`Run`) or in its own (`Start`); a failed
  task cancels the next ones (`KeepGoing` runs them all), `ErrSkip` skips one, `Exclusive` refuses a second action
  of the same record, `After` runs a function at the end. `FailUnfinished` fails the logs left running by a
  stopped application, `DeleteBefore` removes old ones. From ara's `app/actions`, without its `client_id`.

## [v0.18.0] - 2026-11-24

### Added

- websocket: `Chan.Allow` tells whether a user may get the messages of a model (`SendObject`, `SendObjectToUser`,
  `SendObjectID`), for the roles of the application; without it every authorized connection gets them.

## [v0.17.0] - 2026-11-24

### Removed

- **Breaking** websocket: the unknown commands of an authorized connection are ignored, they were relayed to every
  other authorized connection: any user could send the others a message of the server (a logout, an update).

### Fixed

- websocket: `list-users` answers the authorized connections only, it listed the connected users before
  `authorize`.

## [v0.16.1] - 2026-11-14

### Fixed

- websocket: `LogoutUser` takes back the authorization of the user's connections after sending the logout, so a
  client ignoring it gets no more messages until it authorizes again.

## [v0.16.0] - 2026-11-13

### Added

- websocket: the `unsubscribe` command drops the subscriptions of the models sent, or of all models without any.
- cron: `Records`, `Logs` and `LogMessages` publish their changes (`repo.WithEvents`), for live job pages.

### Changed

- **Breaking** sessions: `DeleteByUser` deletes the sessions of the user from every IP address, it matched the
  user's IP too and did not log the user out everywhere.

### Fixed

- sessions: the copy of `BlockedIPs.WithContext` shares the snapshot of `IsBlocked`, its writes left it stale.
- logger: `Log.Create` sets the log to the stored record, which had no ID.

## [v0.15.0] - 2026-11-12

### Added

- handlers: a new package for REST controllers on gin, the port of the controllers of the core based apps.
  - `Controller` groups the actions of a path, `Resource[T]` adds the default index, show, create, update and
    delete actions over a `repo.Repository[T]`, with the writes logged by the user of the session.
  - `Registry` registers the controllers by scope, routes them with `Routes` and encodes as the API structure.
    `ActionOf` gives the middlewares the controller and the action of the request.
  - `Ctx` is the request of an action, which builds the response `{data, meta, errors}` (`Response`, `Errors`).
    `RenderError` aborts a middleware with an error.
  - `ParseQuery` and `ApplyQuery` turn the URL query of a list request (`ids`, `limit`, `offset`, `sort`,
    `fields`, `filter[…]`, `query[…]`, `time[…]`) into a `pg.ModelQuery`, with the columns checked against
    the model and the model hooks `SortBy`, `CustomQueries` and `CustomSort`.
  - `EncodeData` encodes only the fields asked by the client and adds the computed fields of the models
    implementing `ModelWithExtraFields`. `DecodeRecord` sets a record from a request body, without the fields
    with the json option `readonly` (or `createonly` on update), and returns the changes and changed columns.
  - `Controller.CacheRecords` caches the index and show responses in `cacher.Cache`, cleared by the writes of
    the handlers, the repository events or `ClearCache`.
  - The middlewares `CheckIP` (the addresses blocked in `sessions.BlockedIPs`) and `CORS`.
- pg: `FieldColumn`, the column of a model field.

## [v0.14.0] - 2026-11-12

### Added

- pg: `ModelQuery.CountUpTo`, which counts the matching records up to a max, so a count over a big table costs at
  most max rows.
- gql: `Querier.CountLimit`, which makes `FindManyPaginated` count up to a limit: past it, the total is the limit and
  the new `Pagination.TotalCapped` is true. Lists without it keep the exact count.

## [v0.13.1] - 2026-11-11

### Fixed

- logger, cron: the default sorts of `Log`, `CronLog` and `CronRecord` end with the id, so the pages of a paginated
  list do not overlap or skip records with the same time or name.

## [v0.13.0] - 2026-11-10

### Added

- websocket: `NewChanRequest`, whose `AuthorizeRequestFunc` also gets the request that opened the connection, e.g.
  to check the token against the client IP.

## [v0.12.0] - 2026-11-09

### Changed

- cron: a scheduled run claims its time by moving `next_run` to the following one, so instances scheduling the same
  jobs run each time once; the others skip it without logging.
- cron: a running job refreshes its record every minute. A lock without heartbeat for 5 minutes is left by a stopped
  process: a run takes it over and `Register` releases it. **Breaking**: `Register` no longer releases the lock of a
  live instance, and after a crash a job stays locked for up to 5 minutes.

## [v0.11.0] - 2026-11-06

### Added

- cron, statuser, sessions: `SortBy`, the default order of the gql querier when the client gives no sort:
  `CronLog` by `created DESC`, `CronLogMessage` and `StatusRecord` by `id DESC`, `CronRecord` by `name` and
  `BlockedIP` by `ip`.

## [v0.10.0] - 2026-11-05

### Added

- pg: `InsertTx` inserts a model without the model hooks in a transaction, like `Insert` on the connection.

## [v0.9.0] - 2026-11-05

### Added

- validator: `EmailFormat` and `PhoneFormat`, the formats of an email address and a phone number for `Format`,
  `RequiredFormat` and `ValidateFormat`.

## [v0.8.0] - 2026-11-05

### Added

- crypt: `NewDeterministicString` encrypts with a nonce derived from the plain string, the former `NewString`.
- crypt: `SetLegacyKey`, `LegacyPrefix` and `String.IsLegacy` decode the strings of the legacy format, AES-CFB
  prefixed with `:rsa:`. New strings are never written in this format.

### Changed

- crypt: **Breaking** `NewString` encrypts with a random nonce, so the same string encrypts to a different value
  each time. Use `NewDeterministicString` to find a value with an equality query.
- crypt: **Breaking** `String.MarshalJSON` writes the encrypted value instead of `"****"`, and `UnmarshalJSON` keeps
  an encrypted value as it is, so a `String` stored in a JSON column round-trips. GraphQL still masks it, and
  `UnmarshalGQL` always encrypts the value it receives.

## [v0.7.0] - 2026-11-05

### Added

- model: `ParseID` returns the ID in a decimal string, or 0 when the string is not an integer.

## [v0.6.0] - 2026-11-05

### Added

- model: `WithSID`, a model with the `SID` of another system, and `OwnerID`, its SID or its ID.
- logger: `Log.WithOwner` sets the owner of a log to a record that is not a model, like an OpenStack resource.
- logger: `Log.SortBy` lists the logs with the last first in the gql querier.

### Changed

- logger: `Log.WithModel` stores the SID of a model with one as the owner ID, see `model.WithSID`.
- events: `Event.ID` returns the SID of a model with one, see `model.WithSID`, so `gql.GetIDFromEvent` and
  `websocket.ForwardEvents` send the SIDs of these records.
- gql: `Querier.Delete` logs the deleted record as the log data, like `logger.DeleteRecord`.

### Fixed

- gql: `Querier.Delete` uses the `Delete` method of a repository type embedding `repo.Base` or `repo.Cached`, it
  used the `Delete` of the embedded repository.
- logger: `CreateRecord` and `UpdateRecord` log the model given when the create or the update fails, they logged the
  returned record, which may be nil.

## [v0.5.0] - 2026-11-05

### Added

- model: `SID`, a string ID given by another system in any format, like the OpenStack resource IDs, which are not
  always UUIDs. It is encoded as a plain string in JSON and GraphQL.

### Fixed

- model: `UUID.UnmarshalJSON` leaves the UUID unchanged for a JSON `null`, it was set to `"null"`, and decodes the
  escaped characters. `UUID.MarshalJSON` escapes them. A value that is not a string, like a number, is an error.

## [v0.4.0] - 2026-11-05

### Added

- types: `User` has the `RoleID`, `Email` and `Avatar` fields of the user, which `UserFields` does not store.

### Removed

- types: the unused `scope:"admins"` struct tags of `UserFields`.

## [v0.3.1] - 2026-11-05

### Fixed

- pg: `BuildInsert`, and so `CreateModel` and `Insert`, keep a non-zero `created_at` or `updated_at` field set on the
  model, like a record imported with its original creation time, instead of always writing `NOW()`. A zero
  field is still set to `NOW()`.

## [v0.3.0] - 2026-11-05

### Added

- gql: `SetMaxLimit` sets the largest limit of `NewPagination` and `Querier.FindMany`, `MaxLimit` (100) by default.

## [v0.2.0] - 2026-11-05

### Added

- pg: `Config.NullZero` makes the model updates write the zero values, like `""`, `0` or a zero `time.Time`, as
  NULL, as go-pg does by default. A field tagged `db:",usezero"` is still written as it is. Inserts are not
  changed, they already leave the zero values to the column defaults.

## [v0.1.1] - 2026-10-12

### Changed

- cron: parse the specs with `github.com/hashicorp/cronexpr`, the maintained fork, instead of the archived
  `github.com/gorhill/cronexpr`. In a timezone with daylight saving time, a daily job in the repeated hour of
  the fall-back night now runs twice, and a job in the skipped hour of the spring-forward day is skipped that day.

### Fixed

- cron: a day-of-week range ending in 7, like `5-7`, runs on those days, it never ran before.
- cron: a zero-padded month, like `01`, runs in that month, it ran on Dec 1 before.
- cron: a job in the skipped hour of the spring-forward day no longer runs back to back until the clocks jump.

## [v0.1.0] - 2026-10-07

The first tagged release.

[Unreleased]: https://github.com/ordaen/orgo/compare/v0.20.0...HEAD
[v0.20.0]: https://github.com/ordaen/orgo/compare/v0.19.1...v0.20.0
[v0.19.1]: https://github.com/ordaen/orgo/compare/v0.19.0...v0.19.1
[v0.19.0]: https://github.com/ordaen/orgo/compare/v0.18.0...v0.19.0
[v0.18.0]: https://github.com/ordaen/orgo/compare/v0.17.0...v0.18.0
[v0.17.0]: https://github.com/ordaen/orgo/compare/v0.16.1...v0.17.0
[v0.16.1]: https://github.com/ordaen/orgo/compare/v0.16.0...v0.16.1
[v0.16.0]: https://github.com/ordaen/orgo/compare/v0.15.0...v0.16.0
[v0.15.0]: https://github.com/ordaen/orgo/compare/v0.14.0...v0.15.0
[v0.14.0]: https://github.com/ordaen/orgo/compare/v0.13.1...v0.14.0
[v0.13.1]: https://github.com/ordaen/orgo/compare/v0.13.0...v0.13.1
[v0.13.0]: https://github.com/ordaen/orgo/compare/v0.12.0...v0.13.0
[v0.12.0]: https://github.com/ordaen/orgo/compare/v0.11.0...v0.12.0
[v0.11.0]: https://github.com/ordaen/orgo/compare/v0.10.0...v0.11.0
[v0.10.0]: https://github.com/ordaen/orgo/compare/v0.9.0...v0.10.0
[v0.9.0]: https://github.com/ordaen/orgo/compare/v0.8.0...v0.9.0
[v0.8.0]: https://github.com/ordaen/orgo/compare/v0.7.0...v0.8.0
[v0.7.0]: https://github.com/ordaen/orgo/compare/v0.6.0...v0.7.0
[v0.6.0]: https://github.com/ordaen/orgo/compare/v0.5.0...v0.6.0
[v0.5.0]: https://github.com/ordaen/orgo/compare/v0.4.0...v0.5.0
[v0.4.0]: https://github.com/ordaen/orgo/compare/v0.3.1...v0.4.0
[v0.3.1]: https://github.com/ordaen/orgo/compare/v0.3.0...v0.3.1
[v0.3.0]: https://github.com/ordaen/orgo/compare/v0.2.0...v0.3.0
[v0.2.0]: https://github.com/ordaen/orgo/compare/v0.1.1...v0.2.0
[v0.1.1]: https://github.com/ordaen/orgo/compare/v0.1.0...v0.1.1
[v0.1.0]: https://github.com/ordaen/orgo/releases/tag/v0.1.0
