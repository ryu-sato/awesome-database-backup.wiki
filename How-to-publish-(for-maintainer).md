## bump up patch version

### Release next patch version

1. Merge PR whose title "Release v${next patch version}"
    * ex. https://github.com/ryu-sato/awesome-backup/pull/84
2. Publish release prepared as draft
    1. Lookup release from https://github.com/ryu-sato/awesome-backup/releases
    1. Edit release and set follows
        * Target: stable
    1. Publish release

### Prepare next patch version

1. Lookup PR whose title "Bump up patch version" (Bellow referred to as NextPathVersion)
    * ex. https://github.com/ryu-sato/awesome-backup/pull/92
2. Merge NextPathVersion
3. Check the PR has been created whose title is "Release ${next patch version}"

## bump up minor/major version

### Release next minor/major version

1. Change PR whose title "Release v${next patch version}" to "Release v${next minor/major version}" (Bellow referred to as ReleasePR)
2. Bump up version all of "pacakge.json" in this monorepo
    * You can bump version by commenting `/bump-version minor` or `/bump-version major` on ReleasePR
        * ex. https://github.com/ryu-sato/awesome-backup/pull/91#issuecomment-1126922687
        * ex. https://github.com/ryu-sato/awesome-backup/pull/91#issuecomment-1126923158
3. Merge the ReleasePR
4. Publish release prepared as draft
    1. Lookup release from https://github.com/ryu-sato/awesome-backup/releases
    1. Edit release and set follows
        * Target: stable
    1. Publish release

### Prepare next patch version

1. Lookup PR whose title "Bump up patch version" (Bellow referred to as NextPathVersion)
    * ex. https://github.com/ryu-sato/awesome-backup/pull/92
2. Merge NextPathVersion
3. Check the PR has been created whose title is "Release ${next patch version}"
