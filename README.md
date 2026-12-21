# cokuyo-proto

Protocol Buffers definitions for the Cokuyo protocol, used to generate the
server code and the SDKs.

- `cokuyo/v1/`: version 1 of the protocol (package `cokuyo.v1`).
- Releases are git tags such as `v1.0.0`. Within a major version, changes only
  add, so clients of an older minor version keep working. CI checks this with
  [buf](https://buf.build) on every pull request.

Licensed under the MIT license; see [LICENSE](LICENSE).
