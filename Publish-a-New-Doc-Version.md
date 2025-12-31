## Main Documentation

1. Create a subfolder in `versioned_docs`. Follow the existing subfolder naming convention (`version-v1.x`).

1. Copy and paste the contents of `docs` into the subfolder.

1. Duplicate the most recent `sidebars.json` file in `versioned_sidebars`. Rename the file using the existing convention (`version-v1.x-sidebars.json`).

1. Update the `presets` section of the `docusaurus.config.js` file.

    - Update the `lastVersion` value.

    - Under `versions`, update the values for `current` and add fields for the latest release.

        Ensure that the latest release is marked `(Latest)` and the version under development is marked `(Dev)`.

        Example:

        ```
        versions: {
          current: {
            label: 'v1.8 (Dev)',
            path: 'v1.8',
          },
          "v1.7": {
            label: 'v1.7 (Latest)',
            path: 'v1.7',
            banner: `none`
          },
        }
        ```

    - Remove the earliest EOL version from the `versions` list. We only display the latest EOL version to minimize memory usage during the build process.
    
      > **Note**: Docusaurus recommends maintaining [fewer than 10 versions](https://docusaurus.io/docs/versioning#keep-the-number-of-versions-small).

## API Documentation

1. Duplicate the `dev-swagger.json` file in `API`. Rename the file using the existing convention (`v1.x-swagger.json`).

1. If necessary, update the `version-v1.x-sidebars.json` file. You may need to manually add and remove API doc IDs flagged as missing during the build process.

1. Update the `docusaurus-plugin-openapi-docs` section of the `docusaurus.config.js` file.

    - Under `versions`, add fields for the latest release. Ensure that the values contain the correct doc version.

        Example:

        ```
        "v1.7": {
          specPath: "api/v1.7-swagger.json",
          outputDir: "versioned_docs/version-v1.7/api", // No trailing slash
          label: "v1.7",
          baseUrl: "/v1.7/api", // Leading slash is important
        },       
        ```

## Other Files

- `versions.json` file: Add the latest doc version.

- `index.js` file in the `src` folder (path: `src` > `pages` > `index.js`): Update the doc version in the redirect rule.

    Example: `return <Redirect to={`${context.config.baseUrl}v1.4`} />;`

- `README.md` file: Update the **File Location** section.