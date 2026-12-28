# Release Minecraft Pack

This repository uses `.github/workflows/publish-pack-release.yml` to package a Minecraft resource pack or datapack, create a GitHub release with automatically generated release notes, and then publish the same ZIP to Modrinth.

The workflow calls the reusable release workflow from https://github.com/RandomGgames/release-minecraft-pack-workflow.

## Repository setup

Keep the pack metadata and content at the repository root. The workflow expects this layout for a resource pack:

```text
pack.mcmeta
assets/
pack.png # optional
```

For a datapack, use:

```text
pack.mcmeta
data/
pack.png # optional
```

`pack.mcmeta` and the selected content directory are required. `pack.png` is optional. The workflow puts those files into the ZIP at the archive root; other root-level files are not included.

The workflow automatically detects the pack type based on the presence of `assets/` or `data/`. Exactly one of these directories must exist for the workflow to determine the pack type.

The supported Minecraft versions are automatically determined from the pack format specified in `pack.mcmeta`. The workflow supports `pack_format`, `supported_formats`, and `min_format`/`max_format` declarations. Only stable Minecraft releases matching the specified pack format or format range are included.

## Configure Modrinth

1. Create the Modrinth project for this pack. Its project type must match the detected pack type: `resourcepack` or `datapack`.
2. Create a Modrinth API token with permission to publish versions (`VERSION_WRITE`). https://modrinth.com/settings/pats.
3. In the GitHub repository, open **Settings > Secrets and variables > Actions**.
4. Under **Variables > Repository Variables** create a variable named `MODRINTH_PROJECT_ID`. Input the Modrinth project ID as the value.
5. Under **Secrets > Repository secrets** create a new secrete named named `MODRINTH_TOKEN`. Input the Modrinth access token as the value.

The workflow checks these values before creating the GitHub release when Modrinth publishing is enabled. If they are missing, the workflow stops before publishing to either platform.

Modrinth publishing can be disabled when running the workflow. In that case, the Modrinth project identifier and API token are not required.

## GitHub permissions

The workflow requests `contents: write` so `GITHUB_TOKEN` can create the release and upload its ZIP asset. Check repository or organization Actions policies if GitHub reports that the token lacks permission to create releases or tags.

## Publish a release

1. Push the pack files and workflow to the branch you want to release from.
2. In GitHub, open **Actions > Publish pack release > Run workflow** and select that branch.
3. Enter a release tag, such as `1.2.0` or `v1.2.0`. If the `v` is omitted, the workflow adds it.
4. Choose whether to publish the pack to Modrinth. This option is enabled by default.
5. Run the workflow and check its job for the GitHub and Modrinth publishing results.

The ZIP is named `<repository>-<version>.zip`, with the leading `v` omitted from the filename. The GitHub release title includes the repository name, release version, and automatically detected Minecraft version or version range.

## Release behavior

- The workflow packages the pack before publishing. Missing `pack.mcmeta` or both `assets/` and `data/` fails the job before creating a release.
- The workflow automatically detects whether the pack is a resource pack or datapack. Both `assets/` and `data/` cannot be present simultaneously.
- Minecraft versions are determined automatically from the pack format or supported format range in `pack.mcmeta`. If no stable Minecraft releases match, the job fails before publishing.
- GitHub publishing runs first and attaches the ZIP with automatically generated release notes. Modrinth publishing runs only after that step succeeds and only when enabled.
- The generated GitHub notes are also used as the Modrinth version changelog when available.
- `mc-publish` does not generate new notes when the GitHub release for that tag already exists. Use a new tag for a new release; do not reuse a released tag.
- If Modrinth publishing fails after GitHub succeeds, the GitHub release remains published. Review the Modrinth error before retrying; Modrinth may reject a version that was already created.

The workflow uses https://github.com/Kira-NT/mc-publish for both platform uploads.l