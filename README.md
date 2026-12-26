# @imhoff/prettier-config

My personal Prettier config.

## Usage

Usage is based on
[Sharing configurations](https://prettier.io/docs/en/configuration.html#sharing-configurations)
from the Prettier docs.

1. Remove existing `.prettierrc` file, if present.
1. Install the config.

   ```
   npm install -D @imhoff/prettier-config
   ```

1. Add the following to `package.json`:

   ```
   "prettier": "@imhoff/prettier-config",
   ```

## Releasing

Run `npm version <patch|minor|major>`, then `git push --follow-tags`. CI
publishes tags that start with `v` to npm.

npm trusts the `ci.yml` workflow in `imhoffd/prettier-config` to publish the
package, so there is no token to manage. This is set under Trusted Publisher in
the package's settings on npm.
