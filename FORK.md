# This Fork

`lantern-eight/prismarine-block` is a fork of [PrismarineJS/prismarine-block](https://github.com/PrismarineJS/prismarine-block)
kept for the [Mindcraft-CE Fair-Play Integration Fork](https://github.com/lantern-eight/mindcraft-ce), a Minecraft AI
player for Java and Bedrock Edition. It carries work that isn't in an upstream release yet: blocks whose Bedrock
state ids are hashes, and our own fix to Bedrock sign text. Mindcraft installs it from a tag of the `integration` branch.

It is built on release 1.23.0, not on upstream `master`: Pix3lPirat3's and mc-zuri's hashed-id pull request starts
there, and Mindcraft-CE's patch (`patches/prismarine-block+1.23.0.patch`) edits `index.js` by line number for that
release. Upstream `master` has three unreleased commits since (#125, #131, #132: interaction shapes and CI); they
come in with the next release.

## Branches

| Branch | What it is |
|---|---|
| `master` | Upstream's `master`, exactly. Never committed to |
| `integration` | Release 1.23.0 plus everything below, for both editions. Mindcraft pins its tags. Changes come in by merge only |
| `fix/<name>` | One fix of ours, cut from upstream `master`, offered upstream as a pull request |
| `take/<name>` | A change cherry-picked (`-x`) onto `integration`'s base and merged from there, so nothing of `master` comes with it |

## Changes on `integration`

| Change | From | Upstream | Edition | Leaves when |
|---|---|---|---|---|
| Reads a block's metadata, properties and state id by state index when the registry's state ids are hashes, as on a current Bedrock server | @Pix3lPirat3's and @mc-zuri's PR, at `e4fcd1c` (same tree as its head `139fbd0`) | [#129](https://github.com/PrismarineJS/prismarine-block/pull/129) open | Bedrock | A release has #129 |
| Bedrock `getSignText` reads `FrontText` and `BackText` (signs from 1.20 on), and no longer throws | Ours, `fix/bedrock-sign-text`, taken by `take/bedrock-sign-text` | [#136](https://github.com/PrismarineJS/prismarine-block/pull/136) open | Bedrock | A release has #136 |
| A Bedrock block's `hash` is worked out when it is asked for, not for every block made: more than half the time of a search of the world, and nothing in these libraries reads it | Ours, `fix/hash-when-asked`, taken by `take/hash-when-asked` | [#143](https://github.com/PrismarineJS/prismarine-block/pull/143) open | Bedrock | A release has it |

Mindcraft reads Bedrock sign text itself (`src/agent/bedrock/edition.js`), so the sign fix changes nothing the
bot does today; it is here so the fix this fork offered is the one it runs.

## Releases

| Tag | Date | What changed |
|---|---|---|
| `v1.23.0-int.1` | 2026-12-21 | First tag of `integration`: replaces `bedrock-combined` (`e4fcd1c`), which only Mindcraft's Bedrock branch pinned (Java used the npm release). Adds the sign fix |
| `v1.23.0-int.2` | 2026-12-22 | A Bedrock block's `hash` is worked out only when it is asked for (`take/hash-when-asked`). Nothing else |

## Working Here

- **Remotes:** `origin` is this fork, `upstream` is PrismarineJS/prismarine-block.
- **This fork is built on a release.** Merging a `fix/` branch or `master` would bring all of `master` with it. A
  fix or someone's pull request goes in on a `take/<name>` branch cut from `integration`, with its commits
  cherry-picked (`git cherry-pick -x`), merged with `--no-ff`, its row here in the same merge.
- **Upstream released:** merge the new release tag into `integration`; rows it has merged are marked "merged
  upstream" and taken out at the next tag. Mindcraft-CE's patch then has to be made again for the new line numbers.
- **A new fix:** `fix/<name>` from `upstream/master` with a test (that is what is offered upstream), then a
  `take/<name>` as above.
- **Release:** tag the `integration` tip `v<package version>-int.<n>` (annotated, never moved; `<n>` starts at 1 for each upstream version and counts up), add a row
  under Releases, push the branch and the tag, then point Mindcraft's `package.json` at the tag.
- **Testing:** `npm install`, then `npm test` (standard, then mocha). The tests need game data with the Bedrock
  versions Mindcraft uses; install Mindcraft's pinned `node-minecraft-data` beside it (`npm install --no-save
  <its clone or tag>`). 8187 passing, none failing, at `v1.23.0-int.2`.

The system across all the forks is described in Mindcraft's `docs/library-forks.md`.
