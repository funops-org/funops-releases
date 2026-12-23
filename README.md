# FunOps Lab downloads

FunOps Lab turns one Linux server into a private platform for a small engineering or ML team:
Kubernetes, deployments from Git, a secrets manager, monitoring, a team wiki and tested backups.
The `funops` command installs it from one settings file that you keep in your own Git repo.

This repo holds only the finished downloads. The source code is not here.

> **Early release.** It runs on a single server, has been tested on Ubuntu 24.04, and is not signed yet.
> Try it on a machine and data you can afford to lose. Known limits are part of the built-in guides.

## What you need

- A server with Ubuntu 24.04, 4 CPUs, 8 GB of memory and a 50 GB disk, on a private network.
- An empty private Git repo that you can reach over SSH, for example on GitHub.
- For backups: an S3 bucket with a key that can only use that bucket.
- A password manager.

## Download

On the server (use `arm64` instead of `amd64` for an ARM server):

```bash
base=https://github.com/funops-org/funops-releases/releases/latest/download
curl -fLO $base/funops-linux-amd64 -fLO $base/SHA256SUMS
sha256sum --check --ignore-missing SHA256SUMS      # must say: funops-linux-amd64: OK
sudo install -m 0755 funops-linux-amd64 /usr/local/bin/funops
funops version
```

On a Mac you can prepare the settings, but not run the lab: use `funops-darwin-arm64` (Apple chip) or
`funops-darwin-amd64` (Intel), and `shasum -a 256` instead of `sha256sum`.

## Start

```bash
funops guide install      # the full guide, step by step
```

`funops guide` lists the other guides: your first app, day-to-day work, and the known limits.

## Licence

**This is not open source.** You may evaluate `funops` for 90 days inside your own business. Production
use, sharing, resale, offering it as a service, reverse engineering and AI training or text and data
mining are not allowed, except where the law says a licence cannot forbid it. Everything else needs a
signed agreement. Read the full [LICENSE](LICENSE) before you download. The open-source parts inside `funops` keep their own licences, listed in
`THIRD_PARTY_LICENSES.txt` in every release.
