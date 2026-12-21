# cokuyo-proto: instructions for agents

This repository holds the Protocol Buffers definitions of the Cokuyo client
protocol. The server and the SDKs (Rust, TypeScript, Python) generate their
code from it. It is open source under the MIT license.

## Layout

```
buf.yaml             buf configuration: one module, lint and breaking rules
cokuyo/v1/           package cokuyo.v1, the first major version
.github/workflows/   CI: buf lint, buf format and buf breaking
```

## Rules

- One package per major version: `cokuyo.v1`, then `cokuyo.v2`. The folder
  matches the package (`cokuyo/v1/` holds `package cokuyo.v1;`).
- Within a major version, changes only add. `buf breaking` refuses anything
  else on every pull request, compared with the base branch.
- Files must pass `buf lint` (STANDARD rules) and `buf format`.
- A release is a git tag `v<major>.<minor>.<patch>`, such as `v1.0.0`. The
  SDKs and the server pin a tag, never a branch, once released.
- Nothing here may depend on private Cokuyo code. Keep private details out of
  files, issues and pull requests: this repository is public.
- Write everything in English.

## Checking locally

With the buf CLI installed (the version CI uses is in
`.github/workflows/ci.yml`):

```sh
buf lint
buf format --diff --exit-code
buf breaking --against '.git#branch=main'
```
