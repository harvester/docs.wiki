## Content

1. Verify that the following sections are updated:

    | Document Section | Page Title | Page Section | Content |
    | :--- | :--- | :--- | :--- |
    | Upgrade | Upgrading Harvester | Upgrade Paths | Table outlining supported upgrade paths |
    | Upgrade | Upgrading Harvester | Upgrade Paths | Table outlining component versions used in the latest release |
    | Upgrade | Upgrade from v1.?.x to v1.?.x (see note) | - | Page detailing known issues and requirements specific to that upgrade path |
    | Virtual Machines | Virtual Machines | Validated Guest Operating Systems | List of operating systems that have been validated to run in virtual machines |

    > Note: Update the version numbers in the page title to match your target source and destination versions (for example, v1.9.x to v1.10.x).

2. Update canonical links across all published documentation files (including all active versions and the most recent EOL version), and add any missing canonical links.

    For information about implementing canonical URLs, see Google's guides on [canonicalization basics](https://developers.google.com/search/docs/crawling-indexing/canonicalization) and [using the rel="canonical" link element](https://developers.google.com/search/docs/crawling-indexing/consolidate-duplicate-urls#rel-canonical-link-method).

3. Duplicate the following objects, and then place the renamed copies into their respective destination directories:

    | Object | Source Location | Target Destination | Naming Convention |
    | :--- | :--- | :--- | :--- |
    | `docs` directory | Root directory (`./`) | `versioned_docs/` | `version-v1.x` |
    | Latest `sidebars.json` file | Root directory (`./`) |  `versioned_sidebars/` | `version-v1.x-sidebars.json` |
    | `dev-swagger.json` file | `API/` | `API/` | `v1.x-swagger.json` |

    Replace `x` in `v1.x` with the target minor version number (for example, `v1.9-swagger.json` if v1.9 is marked `(Latest)`).

    > **Important**: Ensure that the `versions` object only includes the latest EOL version. Omitting earlier EOL versions minimizes memory usage during the build process. In addition, Docusaurus recommends maintaining [fewer than 10 versions](https://docusaurus.io/docs/versioning#keep-the-number-of-versions-small).

## Configuration

Update the following configuration files:

- `./docusaurus.config.js`

    - **`presets` section**: Update `lastVersion` to the new release. Under `versions`, update the version number in the `current` object, and add an entry for the latest release. Ensure the latest release's label includes `(Latest)` and the development version's label includes `(Dev)`.

      ```js
      lastVersion: 'v1.9',
      versions: {
        current: {
          label: 'v1.10 (Dev)',
          path: 'v1.10',
        },
        "v1.9": {
          label: 'v1.9 (Latest)',
          path: 'v1.9',
          banner: 'none'
        },
      }
      ```

    - **`docusaurus-plugin-openapi-docs` section**: Under `versions`, add fields for the latest release. Ensure all path values reflect the correct version number.

      ```js
      versions: {
        "v1.9": {
          specPath: "api/v1.9-swagger.json",
          outputDir: "versioned_docs/version-v1.9/api", // No trailing slash
          label: "v1.9",
          baseUrl: "/v1.9/api", // Leading slash is important
        },
      },
      ```

    - **`plugins` section**: Update the version string in the redirect rule to match the latest release version.

      ```js
      {
        createRedirects(existingPath) {
          if (existingPath.includes('/v1.9')) {
            return [existingPath.replace('/v1.9', '/latest')];
          }
          return undefined;
        },
      },
      ```

- `./versions.json`: Add the new version string to the top of the array.

    ```json
    [
      "v1.9",
      "v1.8",
      "v1.7",
      "v1.6",
      "v1.5"
    ]
    ```

- `./src/pages/index.js`: Update the target release version string in the home page redirect function.

    ```js
    export default function Home(context) {
      return <Redirect to={`${context.config.baseUrl}v1.9`} />;
    }
    ```