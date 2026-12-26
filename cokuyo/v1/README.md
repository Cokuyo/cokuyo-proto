# cokuyo.v1

Version 1 of the Cokuyo protocol. Every file here declares `package cokuyo.v1;`.

| File | What it holds |
| --- | --- |
| `live.proto` | The live channel: its envelopes, the start and the end of a connection. |
| `values.proto` | Values, and how to read and write them. |
| `subscription.proto` | Following variables and folders. |
| `namespace.proto` | The tree of folders and variables, and how to edit it. |
| `alarm.proto` | How the alarms of a variable are defined. |
| `active_alarms.proto` | Following the alarms that need attention, and acting on them. |
| `publish.proto` | How plant gateways and External drivers send what they read. |
| `history.proto` | The past values of variables. |
| `events.proto` | What happened: alarms, the server itself, and the audit trail. |
| `error.proto` | The error that both channels share. |
| `account.proto`, `role.proto` | The people, the programs and the control room screens that log in, and what they may do. |
| `integration.proto` | Integrations, conversion profiles and the plugins. |
| `gateway.proto` | Plant gateways, and what they and the server tell each other. |
| `notification.proto` | Who is told of the alarms: notifiers, groups and rules. |
| `view.proto` | The views, with their widgets and connectors, and the first one that each role sees. |
| `graphic.proto` | The images and the symbols that a tenant gives to its views, and what the parts of a symbol do. |
| `auth_service.proto`, `accounts_service.proto`, `provider_service.proto`, `screen_service.proto`, `values_service.proto`, `namespace_service.proto`, `tenant_service.proto`, `integration_service.proto`, `history_service.proto`, `events_service.proto`, `notification_service.proto`, `view_service.proto`, `graphic_service.proto`, `gateway_service.proto`, `release_service.proto`, `backup_service.proto`, `machine_service.proto` | The resources of the request channel. |

The rest of the administration is added as they are built.

## The live channel

One WebSocket at `/api/v1/live`, with one binary message in each frame.

1. The client sends `Hello`, and the server answers `Welcome`, or `Goodbye` with
   the error.
2. The client sends each `Request` with a number of its choice, and the `Reply`
   has the same number. Several may wait at once, and their replies may come in
   any order.
3. The server sends `Update` for each subscription, and `Ping` every 10 seconds,
   which the client answers with `Pong`.

What each mode of a subscription to variables gives:

| Mode | Gives | For |
| --- | --- | --- |
| `Latest` | The last value of each variable, at most every 100 ms or the interval chosen | Screens |
| `Every` | Every stored change, in order, from a past batch if asked | Programs that count or copy |
| `Commands` | Only new values to take to a device, whoever gave them, never merged | What takes values to a device |

A subscription to alarms gives those of a folder that are not normal: first the
whole list, in one or more `AlarmUpdate`, and then each one that changes, as it is
now, at most every 100 ms. The client keeps them by id: it replaces those that
arrive and drops those that leave.

## The request channel

REST under `/api/v1`. Each `rpc` has its method and its path in the option
`google.api.http`, which the server and the tools that write clients read. What
it means is in `google/api/http.proto`, copied from
[googleapis](https://github.com/googleapis/googleapis) as it is.

- Bodies are Protobuf (`application/x-protobuf`) or JSON (`application/json`), in
  the standard JSON form of Protobuf. In it, 64-bit integers are texts: `"1001"`.
- The response is JSON, or Protobuf when the request asks for it with
  `Accept: application/x-protobuf`.
- In a `GET` or a `DELETE`, the fields of the request that are not in the path go
  in the query. A repeated one is written several times, and one inside another
  has a dot, such as `folder.path=/north`. An enum is written with its whole name
  or only with what tells its values apart: `mode=HISTORY_READ_MODE_RAW` or
  `mode=raw`. A yes or no is `true` or `false`.
- What fails has an HTTP status and an `Error` as its body.
- Lists come in pages: `page_size` and `cursor` in the request, `next_cursor` in
  the response, empty in the last page.
- An object that people edit has a `revision`: a number that is another one after
  each change. An edit carries the one it started from, and is refused with
  `CONFLICT` when somebody else changed the object since.

## Units

- Fields that end in `_us` are microseconds; a time counts them since 1 January
  1970 UTC. Those that end in `_ms` are milliseconds.
- Ids are numbers given by the server from 1 on, and are never used again.
