# npkg

Nari's package manager, written in Nari.

```sh
npkg init your-project
cd your-project
npkg add vendor/package@^1.2.0
npkg install
```

| Command | Description |
|---------|-------------|
| `npkg init [dir] [name]` | Create `nari.toml` and `src/main.nari` |
| `npkg install [dir]` | Install dependencies using the lockfile |
| `npkg install <pkg[@req]> ...` | Add and install packages in the current project |
| `npkg add [dir] <name[@req]>` | Add a dependency and install it |
| `npkg update [dir]` | Resolve the complete graph again within manifest constraints |
| `npkg list [dir]` | Show installed dependencies |
| `npkg clean [dir]` | Inspect the shared store; preserve installed packages |
| `npkg login [--registry URL]` | Authorize in your browser and save an API key |
| `npkg publish [dir]` | Publish a package |
| `npkg search <query>` | Search the registry |
| `npkg owner ls/add/rm <package> [user]` | Manage package owners |
| `npkg unpublish <package> [--version VERSION]` | Remove a package or version |

Publish supports `--dry-run`, `--allow-dirty`, `--workspace`, `--registry URL`
and `--token KEY`. Prefer `NPKG_TOKEN` over a command-line token to keep it out
of process listings and shell history. A dry run leaves its archive on disk
for inspection. Local path dependencies must be rewritten to registry versions
before publishing. Workspace publishing does this for member dependencies.

Names support `package`, `vendor/package` and `@scope/package`. Versions use

## Installation and integrity

Packages are stored under `$NARI_HOME/store/pkg`, defaulting to
`~/.nari/store/pkg`. `USERPROFILE` is used when `HOME` is absent on Windows.
Registry archives are checked against their full SHA-256 checksum before
extraction. Extraction is limited to 10,000 entries and 256 MiB. Symlinks are
rejected when copying local packages and preparing publish archives.

A complete cached install needs no network. A missing cache entry is restored
using the exact locked registry version and checksum. A changed or missing
locked checksum fails the install. `npkg update` deliberately resolves again
and only replaces the old lockfile after success. Cache entries are staged and
renamed into place after validation. Incomplete or corrupt cache entries are
rejected rather than used. Store identities always use the complete SHA-256
digest; legacy layouts are not supported.

The store is shared across projects. `npkg clean` preserves installed entries
and staging directories because another project or concurrent install may use
them. Automatic garbage collection needs a project-reference index first.

## Registry and credentials

The default registry is `https://npkg.org`. Override it with `NPKG_REGISTRY`,
a saved login, a manifest registry, or a command's `--registry` option.
Manifest registries point directly at an index:

```toml
registries = ["https://example.com/registry/index.toml"]
```

Remote URLs require HTTPS. Plain HTTP is allowed only for local development.
Registry responses and archive downloads have byte limits and a timeout.
Authenticated API requests do not follow redirects.

Publish excludes `.env`, `.env.*`, common credential files, private key files,
`.git`, lockfiles and install markers by default. Review the archive with
`--dry-run`. Custom `.npkgignore` rules can deliberately override defaults if you need it.

## Development

Run from source:

```sh
nari src/main.nari
./bundle.sh v0.1.0
```

Release archives contain `src` and `lib`; the wrapper finds Nari beside itself
or on `PATH`.
