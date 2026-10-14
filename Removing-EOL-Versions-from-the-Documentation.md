The support matrix states the End of Life (EOL) date for each release. The [Document Conventions](https://docs.harvesterhci.io/latest/getting-started/document-conventions/) page defines EOL as follows:

```
"The software has reached the end of its useful life and no further code-level maintenance is provided. You may continue to use the software within the terms of the licensing agreement."
```

The documentation maintains a sliding window of supported releases. Only the most recent EOL version is published alongside active versions, while all older EOL versions are pruned from the configuration.

> Important: Ensure that the documentation includes only the most recent EOL version. Omitting earlier EOL versions minimizes memory usage during the build process. In addition, Docusaurus recommends maintaining [fewer than 10 versions](https://docusaurus.io/docs/versioning#keep-the-number-of-versions-small).

1. Check the EOL dates in the support matrix and determine the most recent EOL version.

   **Example:** On the [v1.5.x support matrix page](https://www.suse.com/suse-harvester/support-matrix/all-supported-versions/harvester-v1-5-x/), the stated EOL date for all v1.5.x releases is December 30, 2026. Once that date passes, v1.5 becomes the most recent EOL version.

1. Update the following configuration files:

    - `./docusaurus.config.js`

        - **`presets` section**: Under `versions`, delete the configuration block for older EOL versions and add `(EOL)` to the most recent EOL version's label.

          *Example (deleting `v1.4` and marking `v1.5` as EOL)*:

          ```js
          "v1.5": {
            label: 'v1.5 (EOL)',
            path: 'v1.5',
            banner: `unmaintained`
          }
          ```

        - **`docusaurus-plugin-openapi-docs` section**: Under `versions`, delete the configuration block for older EOL versions while retaining the block for the most recent EOL version.

          *Example (deleting `v1.4` and retaining `v1.5`)*:

          ```js
          "v1.5": {
            specPath: "api/v1.5-swagger.json",
            outputDir: "versioned_docs/version-v1.5/api", // No trailing slash
            label: "v1.5",
            baseUrl: "/v1.5/api", // Leading slash is important
          }
          ```

    - `./versions.json`: Delete older EOL version strings from the array so that only active versions and the most recent EOL version remain.

        *Example (deleting `v1.4`)*:

        ```json
        [
          "v1.9",
          "v1.8",
          "v1.7",
          "v1.6",
          "v1.5"
        ]
        ```