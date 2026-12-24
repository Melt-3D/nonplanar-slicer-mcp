# Contributing

`npm ci && npm test` builds the server and runs its tests against a stand-in
for the API (`src/server.test.ts`).

It wraps `POST /v1/slices`, described at
[api.melt3d.eu/llms.txt](https://api.melt3d.eu/llms.txt) and
[api.melt3d.eu/v1/openapi.json](https://api.melt3d.eu/v1/openapi.json). A
change to that route's contract comes here too.

Set `MELT3D_API_URL` to use another server instead of
`https://api.melt3d.eu`, such as a local meltslicer-server, or a staging one
on our tailnet: `https://api.internal.melt3d.eu` for Melt-3D/SlicerServer's
`main`, and `https://api.internal.melt3d.eu/pr-N` for its pull request N.

Releasing: bump the version in `package.json`, `src/server.ts` (`VERSION`)
and `server.json` (both places), merge, then tag main with `v<version>` and
push the tag. `.github/workflows/publish.yml` stages the version on npm. Approve
it there with 2FA (the package's Staged Packages tab), which publishes it, then
run `gh workflow run publish.yml --ref main` to list it on the MCP Registry.
