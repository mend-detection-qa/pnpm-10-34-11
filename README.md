# nonregistry-sources-virtual-store

Probe for pnpm 10.34.11 (catalog status: untested, added from the
pnpm 10.34.11 release). Fixture is hand-written; no PM CLI or
registry was used to produce it.

## Feature exercised

Non-registry dependency sources (git, URL tarball, `file:`
directory, `link:` directory) mixed with ordinary registry deps.
pnpm 10.34.11 changed virtual-store directory isolation for these
sources, so each lands in its own `node_modules/.pnpm/` directory.

## Release categories and tree observability

| Category          | Change                                  | Tree-observable? |
|-------------------|-----------------------------------------|------------------|
| storage_layout    | virtual-store isolation for url/git/local | Indirectly (on-disk paths only) |
| install_command   | tarball validation during install       | No (install-time) |
| checksum_signing  | Node.js signature verification          | No |

The Node.js signature verification change is NOT tree-observable.
`packageManager` and `engines.node` are present only so the
toolchain matches; they do not alter the lockfile or the tree.
The virtual-store layout is visible only to a resolver that walks
`node_modules/.pnpm`, which Mend uses as a fallback, not as the
primary source (lockfile-driven).

## Dependencies by source

| Name           | Specifier                              | Source   | Resolved |
|----------------|----------------------------------------|----------|----------|
| is-negative    | `git+https://github.com/kevva/is-negative.git#1d7e288...` | git | commit `1d7e288222b53a0cab90a331f1865220ec29560c` |
| is-positive    | `https://registry.npmjs.org/is-positive/-/is-positive-3.1.0.tgz` | url | 3.1.0 |
| local-file-lib | `file:./vendor/local-file-lib`         | local (file) | 1.0.0 |
| linked-lib     | `link:./libs/linked-lib`               | local (link) | 1.0.0 |
| is-odd         | `^3.0.1`                               | registry | 3.0.1 |
| ms             | `^2.1.3`                               | registry | 2.1.3 |
| is-number      | (transitive of is-odd)                 | registry | 6.0.0 |

## Expected dependency tree

- root -> is-negative, is-odd, is-positive, linked-lib,
  local-file-lib, ms
- is-odd -> is-number@6.0.0
- local-file-lib -> ms@2.1.3 (shared with the root's direct `ms`;
  one entry, two parents)
- is-negative, is-positive, linked-lib, ms, is-number: no deps
- `is-number` is NOT a direct dep of root (strict isolation)
- `linked-lib` has no packages/snapshots entry: `link:` deps are
  only in the importer section and its own deps are not resolved

## Lockfile notes (read before trusting the fixture)

- `lockfileVersion: '9.0'` with `importers`, `packages`,
  `snapshots`, hand-written.
- pnpm normalizes a hosted GitHub git specifier into a codeload
  tarball pinned by commit SHA. The lockfile therefore stores
  `resolution: {tarball: https://codeload.github.com/...<sha>}`,
  not `{type: git, commit, repo}`. The tree classifies the package
  as `git` (from the manifest specifier); the lockfile-level
  evidence is a tarball URL. A parser that maps "tarball" to `url`
  will disagree. This is a deliberate detection target.
- `is-positive` is a URL dep that points at a registry tarball.
  A resolver may misclassify it as `registry`. Also deliberate.
- Integrity hashes for is-positive, is-odd, is-number and ms were
  recalled from memory, not verified against the registry (no
  fetch at generation time). The is-positive and is-odd prefixes
  match the repo's `test_parse_lock.py` fixtures. The version
  `2.1.0` recorded for the pinned `is-negative` commit and the
  `engines` fields were also not verified. If strict fidelity is
  needed, regenerate with `pnpm install --lockfile-only` outside
  this repo.

## Mend config

Bucket A -- default-emit with `pnpm, node` pinned to `10.34.11`
and `20.11.1`. No `whitesource.config` is shipped, so
`scanSettings.configMode` is `"AUTO"`. No additional dimensions
(branch, project token, suppression) are layered on.

## Resolver knowledge (UA javascript.md, section 6 pnpm)

Read from `.knowledge-cache/resolvers/javascript.md` (refreshed
this run). Relevant points:

- Detection is lockfile-driven (`pnpm-lock.yaml`, v9 parser for
  `lockfileVersion` 7.x-9.x). Single document here, no
  `configDependencies`.
- Direct deps come from `importers["."]`; children from
  `snapshots[key]`.
- The resolver notes `link:./path` support and "non-semver
  versions: references to other dependency keys", which covers
  the url/git `version:` values. It does not describe `file:`
  directory or git/url handling in detail, so those parts are
  exploratory, not regression-bound.
- Virtual store fallback path is
  `node_modules/.pnpm/name@version/node_modules/{name}`. For
  url/git/file deps the directory name is derived from the full
  specifier (not `name@version`), which is what the 10.34.11
  storage_layout change touches. Only the fallback depends on it.
- SHA1 enrichment calls `pnpm ls --json --long`; that is a
  runtime step, outside this fixture.
- Not paired with a toggle ON/OFF variant: the pattern is not
  sensitive to a pre-step toggle.
