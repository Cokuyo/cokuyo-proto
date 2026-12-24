# cokuyo-proto

Protocol Buffers definitions for the Cokuyo protocol, used to generate the
server code and the SDKs.

- `cokuyo/v1/`: version 1 of the protocol (package `cokuyo.v1`).
- `google/api/`: Google's description of how a call is made over HTTP, under the
  Apache 2.0 license.
- Releases are git tags. Until `v1.0.0` they are `v0.x`, and anything may still
  change.
- From `v1.0.0` on, changes within a major version only add, so clients of an
  older minor version keep working. CI checks this with
  [buf](https://buf.build) on every pull request.

Licensed under the MIT license; see [LICENSE](LICENSE).
