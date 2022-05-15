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
  commit id:"BumpUpTo_v0.0.2(AUTO)"
  branch TOPIC_1..N
  commit
  checkout master
  merge TOPIC_1..N
  checkout stable
  merge master tag:"v0.0.2"
  checkout master
  commit id:"BumpUpTo_v0.0.3(AUTO)"
```
-->
[![](https://mermaid.ink/img/pako:eNqdkFFLwzAQx79KCJQqjLLNt7w5FfFlE-3eAuPW3Npgk5T0IkjpdzdtV6bDJ9_uLr9f7s91vHAKueBJ0mmrSbCOpaWmZw9NlcYuNaDtxoMtqi0YjKM4aQl92vesTxJpZ1paxgpnjKahOo4KawmONV6emFZC8jesEVpcSc4Iyjj4XGbLLLYjWGHx4QKxac-1uwmm2Te5O4zO-uZ-n-9uJ_O8M9-9vjwcVlm2_R3pj48N-hKvhRm7ZJ-wSfuZeP2PxHdzYr7g8d94XhXP3w2S5FShQclFLBWeINQ0bOgjGhoFhE9Kk_NcnKBuccEhkHv_sgUX5APO0KOG0oM5U_032T6hVw)](https://mermaid-js.github.io/mermaid-live-editor/edit#pako:eNqdkFFLwzAQx79KCJQqjLLNt7w5FfFlE-3eAuPW3Npgk5T0IkjpdzdtV6bDJ9_uLr9f7s91vHAKueBJ0mmrSbCOpaWmZw9NlcYuNaDtxoMtqi0YjKM4aQl92vesTxJpZ1paxgpnjKahOo4KawmONV6emFZC8jesEVpcSc4Iyjj4XGbLLLYjWGHx4QKxac-1uwmm2Te5O4zO-uZ-n-9uJ_O8M9-9vjwcVlm2_R3pj48N-hKvhRm7ZJ-wSfuZeP2PxHdzYr7g8d94XhXP3w2S5FShQclFLBWeINQ0bOgjGhoFhE9Kk_NcnKBuccEhkHv_sgUX5APO0KOG0oM5U_032T6hVw)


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
3. Merge the ReleasePR
4. Publish release prepared as draft
    1. Lookup release from https://github.com/ryu-sato/awesome-backup/releases
    1. Edit release and set follows
        * Target: stable
    1. Publish release
