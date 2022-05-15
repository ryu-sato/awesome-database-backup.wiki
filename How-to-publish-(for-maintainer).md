## Release flow

Released source code is represented by a "stable" branch.

To release, merge the "master" branch into the "stable" branch.
The topic branches merged into the "master" branch are then incorporated into the "stable" branch.

<!-- mermaid source codes. Since mermaid notation is not available on the Wiki, We use the "Mermaid Live Editor". https://mermaid-js.github.io/
```mermaid
%%{init: { 'gitGraph': {'mainBranchName': 'master'}} }%%
gitGraph
  commit
  branch stable
  commit id:"Release1" tag:"v0.0.1"
  checkout master
  commit id:"BumpUpTo_v0.0.2(AUTO_PR)"
  branch TOPIC_1..N
  commit
  checkout master
  merge TOPIC_1..N
  checkout stable
  merge master tag:"v0.0.2"
  checkout master
  commit id:"BumpUpTo_v0.0.3(AUTO_PR)"
```
-->
[![](https://mermaid.ink/img/pako:eNqdkcFqwzAMhl_FGEI2KKHtbr6t2xi7tKVLb4GgxmpiFtvBkQcj5N3nJC3tyk69SfL3WT92xwsrkQseRZ0yigTrWFwqenfQVHHoYg3KrByYolqDxjAKk5bQxX3P-ijKzJnODGOF1VrRUB1GhbUEhxovR0xJkfEd1ggtLjLOCMow-J4n8yS0I1hh8WU9sWnPrbvyutk3qc1HZ_nwvE83-Xb3OMmntelm-_GSL5Jk_TfVP3drdCXeCmfsEn_CJu069PKO0E9XofmMh6vDI8vwCd3gZZwq1JhxEUqJR_A1DUv6gPpGAuGbVGQdF0eoW5xx8GQ_f0zBBTmPZ-hVQelAn6j-F6cdo1k)](https://mermaid-js.github.io/mermaid-live-editor/edit#pako:eNqdkcFqwzAMhl_FGEI2KKHtbr6t2xi7tKVLb4GgxmpiFtvBkQcj5N3nJC3tyk69SfL3WT92xwsrkQseRZ0yigTrWFwqenfQVHHoYg3KrByYolqDxjAKk5bQxX3P-ijKzJnODGOF1VrRUB1GhbUEhxovR0xJkfEd1ggtLjLOCMow-J4n8yS0I1hh8WU9sWnPrbvyutk3qc1HZ_nwvE83-Xb3OMmntelm-_GSL5Jk_TfVP3drdCXeCmfsEn_CJu069PKO0E9XofmMh6vDI8vwCd3gZZwq1JhxEUqJR_A1DUv6gPpGAuGbVGQdF0eoW5xx8GQ_f0zBBTmPZ-hVQelAn6j-F6cdo1k)


## bump up patch version

1. Merge PR whose title "Release v${next version}"
    * ex. https://github.com/ryu-sato/awesome-backup/pull/84
2. Publish release prepared as draft
    1. Lookup release from https://github.com/ryu-sato/awesome-backup/releases
    1. Edit release and set follows
        * Target: stable
    1. Publish release

## bump up minor/major version

1. Change PR whose title "Release v${next patch version}" to "Release v${next minor version}" (Bellow referred to as ReleasePR)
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
