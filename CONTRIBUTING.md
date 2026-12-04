# Contributing

Issues and pull requests are welcome.

1. Open an issue first for anything bigger than a small fix, so we can agree on
   the approach.
2. Run the checks from [Development](README.md#development) before you push:
   `npm run typecheck`, `npx biome check .`, `npx vitest run` and
   `go -C checker test ./...`.
3. A change to a checker rule needs a test, and should say how it moves the
   numbers in [How well it works](README.md#how-well-it-works).
