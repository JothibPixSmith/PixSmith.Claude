---
name: npm-pinned-versions
description: Mandatory rule for anything npm. Every package version is locked to an exact static version (1.2.3), never a range (^, ~, *, x, >=, latest). Covers installing, adding, upgrading and removing packages, package.json edits, .npmrc, lockfiles, npx and CI installs. Use whenever running npm/npx commands, editing package.json, adding or updating a dependency, or setting up a Node.js project.
---

# npm: exact pinned versions only

Every version in `package.json` is an **exact, static version**. Ranges are never acceptable.

## The rule

```jsonc
// ❌ Never
"dependencies": {
  "express": "^4.21.2",
  "zod": "~3.24.1",
  "lodash": "*",
  "react": "latest",
  "axios": ">=1.7.0",
  "dayjs": "1.x",
  "my-lib": "github:org/my-lib#main"
}

// ✅ Always
"dependencies": {
  "express": "4.21.2",
  "zod": "3.24.1",
  "lodash": "4.17.21",
  "react": "19.0.0",
  "axios": "1.7.9",
  "dayjs": "1.11.13",
  "my-lib": "github:org/my-lib#3f9c2a1e8b7d4c6f0a1b2c3d4e5f6a7b8c9d0e1f"
}
```

The rule applies to `dependencies`, `devDependencies`, `optionalDependencies` and `overrides`:
- Pin pre-releases exactly too (`5.0.0-beta.3`).
- Pin git dependencies to a full commit SHA, never a branch or tag.
- Workspace packages inside a monorepo may use `workspace:` or `file:` references, because they aren't fetched from a registry.
- `peerDependencies` in a library you **publish** may keep a range so consumers can resolve it. Pin the matching `devDependencies` entry exactly. Ask the user if you're unsure whether the package is published.

## Installing and upgrading

Always say the exact version and save it exactly:

```bash
npm install express@4.21.2 --save-exact
npm install -D typescript@5.7.3 --save-exact
```

- **Before adding a package,** look up the current version with `npm view <pkg> version` (or `npm view <pkg> versions --json` for older lines). Pin that version. Don't guess a version from memory.
- **To upgrade,** run `npm outdated` and choose the target version. Install it with `npm install <pkg>@<version> --save-exact`. Read the changelog for major bumps. Don't use `npm update` as the upgrade tool, and never `npm install <pkg>@latest` without pinning the result.
- **To remove,** use `npm uninstall <pkg>`. Then confirm it's gone from both `package.json` and the lockfile.
- **npx:** use a pinned version, e.g. `npx create-vite@6.1.1`, or call the copy pinned in `devDependencies` through an npm script. Never a bare `npx <pkg>` for something not already in the project.

## Project setup

Commit an `.npmrc` at the repo root:

```ini
save-exact=true
engine-strict=true
```

- **Lockfile:** commit `package-lock.json` and never delete it to "fix" an install. Resolve lockfile conflicts by checking out one side and re-running `npm install`.
- **CI and Dockerfiles:** use `npm ci`, never `npm install`, so the lockfile is the source of truth.
- **Node itself:** pin it in `.nvmrc` / `.node-version` (e.g. `22.12.0`), and to an exact image tag in Dockerfiles.

## Checking an existing project

List every entry that isn't pinned exactly:

```bash
jq -r '[.dependencies, .devDependencies, .optionalDependencies, .overrides]
  | map(select(. != null) | to_entries[]) | .[]
  | select(.value | type == "string")
  | select(.value | test("^(\\d+\\.\\d+\\.\\d+(-[0-9A-Za-z.-]+)?|workspace:.*|file:.*|.+#[0-9a-f]{40})$") | not)
  | "\(.key): \(.value)"' package.json
```

To fix them, pin each one to the version the lockfile already resolved (`npm ls <pkg> --depth=0`), so behaviour doesn't change. Then run `npm install` and confirm the lockfile diff only changes the specifiers. Report what you pinned.

## Code review

Report every range, `latest`, unpinned `npx`, `npm install` in CI, or missing/deleted lockfile in the diff as a finding.
