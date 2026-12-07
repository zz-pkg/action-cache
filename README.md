# zz-cache-action

A small GitHub Action that caches your `zz` package store between workflow runs. It restores `~/.zz` at the start of your job and, if your lockfile or `package.json` changed, saves the updated store back to GitHub Cache when the job finishes.

## Usage

Drop it into your workflow before you run `zz install`:

```yaml
steps:
  - uses: actions/checkout@v4

  - name: Cache zz store
    uses: zz-pkg/action-cache@v1

  - name: Install dependencies
    run: zz install
```

If you want the action to run `zz install` for you right after restoring the cache, set `install: 'true'`:

```yaml
  - uses: zz-pkg/action-cache@v1
    with:
      install: 'true'
```

## Inputs

| Input | Default | Description |
| --- | --- | --- |
| `store-path` | `~/.zz` | Where `zz` keeps its store. Change this if you set a custom store path. |
| `key-prefix` | `zz-store` | Prefix used for the GitHub Cache key. |
| `install` | `'false'` | Set to `'true'` to run `zz install` automatically after restoring. |

## Outputs

| Output | Description |
| --- | --- |
| `cache-hit` | `'true'` if an exact cache match was found for the current lockfile. |

## How it works

Under the hood, this action wraps `actions/cache@v4`. It hashes your `zz.lockb` and `package.json` files to build the cache key, falling back to the most recent `zz-store-<os>-` cache if nothing matches exactly. When the job wraps up, `actions/cache` automatically uploads the store if the key was a miss.

## Contributing

Issues and pull requests are welcome! See [CONTRIBUTING.md](CONTRIBUTING.md) for details.

## License

MIT — see [LICENSE](LICENSE).
