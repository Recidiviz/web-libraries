# Recidiviz Web Libraries

Packages shared across the Recidiviz web platform.

This is a multi-package repository. The individual packages (found in `packages/*`) have their own README files with more detailed information about their use.

## Packages in this repository

All npm packages should be scoped to the `@recidiviz` organization.

[@recidiviz/design-system](./packages/design-system/README.md)

[@recidiviz/eslint-config](./packages/eslint-config/README.md)

[@recidiviz/tsconfig](./packages/tsconfig/README.md)

## Development

Packages are versioned independently of one another and have separate dependencies. Dependencies are managed with [`yarn`](https://classic.yarnpkg.com/lang/en/). For convenience, a postinstall script will install dependencies for all packages when you run `yarn install` in the root package.

## Releasing packages

The release process is semi-automated and relies on Github Actions. When you are ready to release a package, you should perform the following steps:

1. Increment the version number in the `package.json`, following [semantic versioning](https://docs.npmjs.com/about-semantic-versioning) conventions. Update the CHANGELOG.md for the package you are updating.
1. Open a pull request to update the `package.json`,
1. Once that pull request is merged, create a Github Release on `main` for that package. Include a changelog in the body of the Release. The tag for this release **must** follow the naming convention `[package]@[version-number]`, where `package` matches the name of the package's directory (e.g., `eslint-config` for `packages/eslint-config`). The version number should also match the version bump you just merged.
1. When that release is created, a Github Action ([publish-packages.yml](./.github/workflows/publish-packages.yml)) **stages** the package matching the tagged name on npm, using [trusted publishing](https://docs.npmjs.com/trusted-publishers) (no npm token is stored in this repository). A staged version is uploaded to npm but is **not** published or installable until it is approved. The job log ends with a line like `+ @recidiviz/[package]@[version-number] (staged with id [stage-id])`.
1. A maintainer of the package on npm, with two-factor authentication enabled on their account, approves the staged version. From the CLI (using the same npm version as the workflow, `npm install -g npm@11.21.3`, and logged in with `npm login`):

   ```sh
   npm stage list @recidiviz/[package]   # find the stage id for the version
   npm stage approve [stage-id]          # prompts for your 2FA code, then publishes
   ```

   Staged versions can also be reviewed and approved from the package on npmjs.com while signed in as a maintainer. To inspect the contents before approving, run `npm stage download [stage-id]`; to discard a staged version, run `npm stage reject [stage-id]`.

1. Confirm the new version is live with `npm view @recidiviz/[package] version`.

If the publish job fails, check its log. The most common cause is that the package has no trusted publisher configured on npmjs.com (package settings), or that it does not allow staged publishing. It should point to the `Recidiviz/web-libraries` repository and the `publish-packages.yml` workflow. Once that is fixed, re-run the failed job from the release's workflow run.
