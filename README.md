# setup-pratique

Installs every package in a GitHub Actions job through your [Pratique](https://pratique.dev) package firewall.
One step sets up npm, pnpm, Yarn, Bun, pip, uv, Go, Composer, Maven, Gradle and NuGet, then checks that each one
really uses Pratique.

```yaml
- uses: pratiquedev/setup-pratique@v1
  with:
    server: https://pratique.example.com
    token: ${{ secrets.PRATIQUE_TOKEN }}
- run: npm ci
```

Create a bot token for the repository on your server and save it as the `PRATIQUE_TOKEN` secret:

```sh
pratique token create --bot --days 365
```

| Input | | |
|---|---|---|
| `server` | required | Your Pratique server's URL |
| `token` | required | The repository's bot token |
| `doctor` | `true` | Fail unless every installed package manager uses Pratique |

Runs on Linux, macOS and Windows runners, x64 and ARM64. `pratique-connect` stays on the `PATH` for later steps.

Caches restored by `actions/setup-node`, `setup-python`, `setup-go` or `actions/cache` can hold packages downloaded
before you added this step, and those never reach Pratique. Clear those caches, or change their key, once.
