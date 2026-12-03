# Catalog Withdrawal Test

A small official RentnerProxy app for verifying first submission, signed catalog publication, and workflow-driven updates. The app saves one greeting in its installation and requests only its own greeting permissions.

## Development

Use AMD64 or ARM64 Linux with the Bun version from `package.json`, GNU tar and `zstd`.

```sh
bun install --frozen-lockfile --ignore-scripts
bun run dev
bun run check
bun run test
bun run build
```

The local development host starts the real backend with synthetic installation data. GitHub CI checks and builds the app on both Linux architectures.
