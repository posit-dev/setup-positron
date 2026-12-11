# setup-positron

GitHub Action for running Positron API tests.

This is a composite action that runs Positron API integration tests inside a
downloaded [Positron](https://github.com/posit-dev/positron) build. It works on Linux and macOS runners.

The action assumes the repository is already checked out, Node.js is available,
and the project has been built. It does **not** check out the repo, set up
Node, or build — the calling workflow is responsible for those steps.

## Inputs

| Input               | Default            | Description                                                          |
| ------------------- | ------------------ | -------------------------------------------------------------------- |
| `positron-channel`  | `stable`           | Positron build channel to test against: `stable` or `daily`.         |
| `working-directory` | `.`                | Directory to run the test command in.                                |
| `run`               | `yarn test-positron` | Command that runs the Positron API tests.                          |

The `positron-channel` input is passed through as the `POSITRON_CHANNEL`
environment variable, which the test launcher reads to pick which Positron build
to download.

## Usage

```yaml
jobs:
  test-positron:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: latest
      # ...install dependencies and build your project...
      - uses: posit-dev/setup-positron@v1
        with:
          positron-channel: stable
          # Positron is an Electron app and needs a display server on Linux.
          run: xvfb-run -a npm run test-positron
```

### Linux runners need a display server

Positron is an Electron app, so on Linux the test command must run under a
display server. The action runs your command as given and does not provide
one. Wrap the command in `xvfb-run -a`, as in the example above. Without it the
run fails with `Missing X server or $DISPLAY`.

On macOS runners no wrapper is needed:

```yaml
      - uses: posit-dev/setup-positron@v1
        with:
          positron-channel: stable
          run: npm run test-positron
```

### Pin to `v1`

Use `posit-dev/setup-positron@v1` instead of `@main`, so changes to this
action can't break your CI unexpectedly.
