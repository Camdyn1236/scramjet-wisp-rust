# epoxy
Epoxy is an encrypted proxy for browser javascript.
It allows you to make requests that bypass CORS without compromising security by running SSL/TLS inside webassembly and using the [Wisp protocol](https://github.com/mercuryworkshop/wisp-protocol/) to proxy TCP connections.

It also has a Wisp library implementation for Rust and a performant Wisp server built in Rust.

See the [client readme](client/README.md) and [server readme](server/README.md) for instructions on how to build and use them.

## Deploy the Wisp server

The repository includes a Dockerfile for deploying `epoxy-server` to Railway or Render. Both platforms provide a `PORT` environment variable, which the server uses automatically.

- Railway: deploy this repository and let `railway.json` use the Dockerfile.
- Render: create a Blueprint from `render.yaml`, or use the Dockerfile as a Web Service.

The server listens on `0.0.0.0:$PORT` when `PORT` is set. Locally, it defaults to `127.0.0.1:4000`.

The server uses a single-threaded async runtime by default, 2 KiB direct-copy buffers, 8 KiB speed-limit buffers, and a single jemalloc arena to minimize idle and per-user RAM.
