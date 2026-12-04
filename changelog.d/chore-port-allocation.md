### Changed

- The local Vite dev server and `vite preview` now use `strictPort`: when port `5273` is already taken, Vite fails at start instead of moving to the next free port, which the OAuth redirect and the API's CORS allow-list would reject. Preview stays on `5273`, the only origin those accept locally. `SETUP.md#ports` describes the stack's slot in a shared local port allocation, reserves the block `41100`–`41199` for new local ports, and adds the test Postgres (`5533`), the fake Bungie e2e host (`8090`) and the preview server to its port table.
