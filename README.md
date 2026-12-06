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

## Record builds and projects

Add `record` as the job's last step to fill Pratique's Builds and Projects pages. Every run becomes a build, with
the packages its lockfiles name. A push to the default branch also sets the repository's project. The step fails
if a package the build used is reported as malware.

```yaml
- uses: pratiquedev/setup-pratique/record@v1
  if: ${{ !cancelled() }}
  with:
    server: https://pratique.example.com
    token: ${{ secrets.PRATIQUE_TOKEN }}
    status: ${{ job.status }}
```

| Input | | |
|---|---|---|
| `server` | required | Your Pratique server's URL |
| `token` | required | The repository's bot token |
| `status` | `success` | The job's result: pass `${{ job.status }}` |
| `paths` | `.` | Lockfiles or folders to scan, separated by spaces. Name the real lockfiles if test fixtures hold broken ones |
| `version` | `0.3.0` | The `ghcr.io/pratiquedev/pratique` image tag that does the reporting |

Linux runners only, since it runs the CLI with Docker.

Caches restored by `actions/setup-node`, `setup-python`, `setup-go` or `actions/cache` can hold packages downloaded
before you added this step, and those never reach Pratique. Clear those caches, or change their key, once.
