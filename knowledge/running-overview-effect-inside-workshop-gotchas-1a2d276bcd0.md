<!-- author: self; chat: 8d43910cd7064048a0396b1cccc88153 -->
Learned 2027-01-01 while first getting the app to run.

- The runner puts `exec` before a service's `start`, so a leading `VAR=value` or `{ ...; }` fails. Use a program, e.g. `sh -c '...'`.
- A service gets a peer's address only through `depends_on` or `${server.url}`.
- Containers run as `nobody` and cannot write the checkout. `server/cache` is made by `setup`/`preflight` on the host. Plain start does not run preflight, so a fresh install needs setup run first.
- The Vite dev server does not work here (config temp file, file watch limit); the client is built and served with `vite preview`.
- 4 GB machine: server capped at 2 GB, `update: replace`.
- The root repo is public on GitHub; anything in workshop.app.json is published.