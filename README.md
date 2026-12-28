# Release Minecraft Pack

This repository uses [`.github/workflows/publish-pack-release.yml`](.github/workflows/publish-pack-release.yml) to package a Minecraft resource pack or datapack, create a GitHub release with automatically generated release notes, and then publish the same ZIP to Modrinth.

## Repository setup

Keep the pack metadata and content at the repository root. The workflow expects this layout for a resource pack:

```text
pack.mcmeta
assets/
pack.png       # optional
```

For a datapack, use:

```text
pack.mcmeta
data/
pack.png       # optional
```

`pack.mcmeta` and the selected content directory are required. `pack.png` is optional. The workflow puts those files into the ZIP at the archive root; other root-level files are not included.

## Configure Modrinth

1. Create the Modrinth project for this pack. Its project type must match the type selected when publishing: `resourcepack` or `datapack`.
2. Create a Modrinth API token with permission to publish versions (`VERSION_WRITE`). https://modrinth.com/settings/pats.
3. In the GitHub repository, open **Settings > Secrets and variables > Actions**.
4. Under **Variables > Repository Variables** create a variable named `MODRINTH_PROJECT_ID`. Input the Modrinth project ID as the value.
5. Under **Secrets > Repository secrets** create a new secrete named named `MODRINTH_TOKEN`. Input the Modrinth access token as the value.

The workflow checks these values after the GitHub release is created. If they are missing, the release workflow will stop. If invalid, a GitHub release will still be made but publishing to Modrinth will fail.

## GitHub permissions

The workflow requests `contents: write` so `GITHUB_TOKEN` can create the release and upload its ZIP asset. Check repository or organization Actions policies if GitHub reports that the token lacks permission to create releases or tags.

## Publish a release

1. Push the pack files and workflow to the branch you want to release from.
2. In GitHub, open **Actions > Publish pack release > Run workflow** and select that branch.
3. Enter a release tag, such as `1.2.0` or `v1.2.0`. If the `v` is omitted, the workflow adds it.
4. Enter a Minecraft version or supported version range, such as `1.21.5` or `[1.21,1.22)`.
5. Choose `resourcepack` or `datapack` to match both the files in the repository and the Modrinth project type.
6. Run the workflow and check its job for the GitHub and Modrinth publishing results.

The ZIP is named `<repository>-<version>.zip`, with the leading `v` omitted from the filename. The GitHub release title includes the repository name and Minecraft version input.

## Release behavior

- The workflow packages the pack before publishing. Missing `pack.mcmeta`, `assets/`, or `data/` for the selected type fails the job before creating a release.
- GitHub publishing runs first and attaches the ZIP with automatically generated release notes. Modrinth publishing runs only after that step succeeds.
- The generated GitHub notes are also used as the Modrinth version changelog when available.
- `mc-publish` does not generate new notes when the GitHub release for that tag already exists. Use a new tag for a new release; do not reuse a released tag.
- If Modrinth publishing fails after GitHub succeeds, the GitHub release remains published. Review the Modrinth error before retrying; Modrinth may reject a version that was already created.

The workflow uses [Kira-NT/mc-publish](https://github.com/Kira-NT/mc-publish) for both platform uploads.
