This guide covers the creation of Harvester release notes for both minor and patch releases. SUSE Virtualization release notes are created separately and are derived from the completed Harvester release notes.

Although the source files reside in `https://github.com/harvester/release-notes/`, this process documentation is located in the `harvester/docs` repository because GitHub Wikis are disabled in the release notes repository.

## Ownership and PR Creation

| Release Type | Release Notes PR Creator | Primary Writer Responsibilities |
| :--- | :--- | :--- |
| Minor release | Doc Writer | Create the PR and prepare all writer-owned sections (see workflow below). |
| Patch release | Release Captain | Review and add release-specific content (such as warnings, deprecations, and security notices). |

## Doc Writer Workflow (Minor Releases)

When creating the release notes PR for a minor release, perform the following tasks:

1. Duplicate the previous minor version's release notes file.
2. Remove outdated or non-applicable content.
3. Update URLs in reused text (for example, installation and upgrade documentation links).
4. Write feature descriptions for the `Highlights` section:
    - Draft a concise description for every GitHub issue labeled highlight.
    - Include links to relevant documentation pages, YouTube demo videos, and GitHub issues for each highlighted feature.
5. Draft or review release-specific content requested by Engineering and Product Management (such as security notices, deprecations, or warnings).
6. Create the PR and tag relevant stakeholders for review.

## Release Notes Section Responsibility Matrix

Use the matrix below to determine section ownership and related tasks based on the release type:

| Minor Release | Patch Release | Section | Owner | Doc Writer Tasks |
| :--- | :--- | :--- | :--- | :--- |
| &check; | &check; | Title and introduction | Doc Writer | Reuse previous content; update version numbers and documentation URLs. |
| &check; | &check; | Downloads | Release Captain | N/A |
| &check; | &check; | Installation | Doc Writer | Reuse previous content; update target version in documentation URLs. |
| &check; | &check; | Upgrades | Doc Writer | Reuse previous content; update target version in documentation URLs. |
| &check; | &cross; | Highlights | Doc Writer | Draft descriptions for all GitHub issues labeled `highlight`; include doc, video, and issue links. |
| **Cond.** | **Cond.** | Deprecation and Removals | Doc Writer | Draft descriptions using information gathered from documentation PRs. |
| &cross; | **Cond.** | Security Fixes | Cond. | Edit draft content provided by stakeholders. |
| &check; | &check; | Features | Release Captain | N/A |
| &check; | &check; | Enhancements | Release Captain | N/A |
| &check; | &check; | Bug Fixes | Release Captain | N/A |
| &check; | **Cond.** | Known Issues | Release Captain | N/A |
| &check; | **Cond.** | Others | Release Captain | N/A |
| &check; | &check; | Components | Release Captain | N/A |
| &check; | &check; | Contributors | Release Captain | N/A |

**Legend**:
&check; = Mandatory section for this release type
&cross; = Omit for this release type
**Cond.** = Conditional (include only if applicable or requested by stakeholders)