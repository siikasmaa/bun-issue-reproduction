# Bun workspaces issue

In order to reproduce the issue with Bun workspace directories that are in camelCase on Linux:

1. Start the container and include the project inside it: `docker run -it --rm --volume ./:/home/bun/app oven/bun:1.2.19-alpine /bin/sh`
2. Run `bun run --filter 'kebab-case' test` to view the error

It should print `error: ENOENT` and exit.
