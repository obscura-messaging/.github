# Obscura

End-to-end encrypted messaging built on the Signal Protocol.

## Repositories

| Repository | Role |
| --- | --- |
| [`obscura-app`](https://github.com/obscura-messaging/obscura-app) | React Native mobile client (Android & iOS) with a shared Rust core, `obscura-core`, that owns Signal sessions, encrypted storage, and the client protocol |
| [`obscura-server`](https://github.com/obscura-messaging/obscura-server) | Minimalist Rust relay server routing opaque encrypted envelopes and managing prekeys, attachments, and WebSocket gateways |
| [`obscura-proto`](https://github.com/obscura-messaging/obscura-proto) | Shared Protocol Buffer wire transport schema pinned by both `obscura-server` and `obscura-app` |
