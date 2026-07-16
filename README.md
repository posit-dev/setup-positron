# setup-positron

GitHub Action for running Positron API tests.

This is a composite action that runs Positron API integration tests inside a
downloaded [Positron](https://github.com/posit-dev/positron) build. It currently supports `mac-os` runners.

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
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: latest
      # ...install dependencies and build your project...
      - uses: posit-dev/setup-positron@main
        with:
          positron-channel: stable
```
