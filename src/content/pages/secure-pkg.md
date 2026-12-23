---
layout: page
title: Secure Package Management
description: Practical npm and Python settings that block most malicious-package attacks.
permalink: /secure-pkg/
---

Most supply chain attacks rely on two things: you install a bad version within hours of its release, and it runs code during the install. You can close both gaps with free settings.

**Last reviewed: December 23, 2026.**

## Do these first

1. **Wait before installing new releases.** Malicious versions are usually pulled within hours.
2. **Block install scripts** unless you've approved the package.
3. **Commit your lockfile**, and install only from it in CI.
4. **Keep secrets away from installs.** Use short-lived tokens and give build jobs only what they need.

A valid provenance badge isn't proof that a package is safe. Several 2026 attacks published through the project's own hijacked release pipeline.

## npm

[npm 12](https://github.com/orgs/community/discussions/198547) blocks dependency install scripts by default, along with Git and remote URL dependencies. Upgrade first, then add a waiting period in `.npmrc`. The value is in days and needs npm 11.10 or newer:

```ini
min-release-age=3
```

Approve only the scripts you need:

```bash
npm approve-scripts --allow-scripts-pending   # list what's waiting
npm approve-scripts esbuild                   # approve one package
npm ci                                        # install exactly what's locked
```

## pnpm

Current pnpm versions turn on the main protections for you:

| Setting | What it does | Default |
| :--- | :--- | :--- |
| `minimumReleaseAge` | Waits before using a new version, in minutes | `1440` (1 day) |
| `strictDepBuilds` | Fails if an unapproved build script appears | On |
| `blockExoticSubdeps` | Blocks Git and tarball sources in transitive dependencies | On |
| `trustPolicy` | `no-downgrade` rejects a release with weaker publishing evidence than earlier ones | Off |

On pnpm 10, set them yourself. Either way, keeping them in `pnpm-workspace.yaml` makes the policy visible:

```yaml
minimumReleaseAge: 4320   # 3 days
strictDepBuilds: true
blockExoticSubdeps: true
trustPolicy: no-downgrade
allowBuilds:
  esbuild: true
```

Run `pnpm approve-builds` to review pending scripts. To move an npm project over, run `pnpm import` while `package-lock.json` is still there, then delete it.

## Python with uv

Installing from a source distribution runs the package's build code. Wheels don't run code at install time, so refuse source builds where you can. In `pyproject.toml`:

```toml
[tool.uv]
exclude-newer = "3 days"
no-build = true
```

```bash
uv add requests               # add a dependency and update uv.lock
uv sync --locked              # fail if the lockfile is out of date
uv export -o requirements.txt # only if another tool needs it
```

If a package ships only as source, build it somewhere isolated instead of turning source builds back on everywhere. A wheel can still run code when Python starts or when you import it, so waiting still matters.

## CI

Pin actions to a full commit hash. Tags can be moved to malicious code.

```yaml
permissions:
  contents: read
steps:
  - uses: actions/checkout@<full-commit-sha>
  - uses: astral-sh/setup-uv@<full-commit-sha>
  - run: uv sync --locked --no-build
```

For a team, a registry proxy such as Artifactory or Nexus can apply the waiting period to everyone.

## If you installed a bad version

1. Isolate the machine or runner. Treat it as compromised, not out of date.
2. From a **clean** machine, rotate every token, key, and password it could reach.
3. Check your GitHub account and npm packages for repositories, workflows, or releases you didn't create.
4. Look for changes to editor and AI agent config, such as `.vscode/` and `.claude/`. The ChainDrop worm used those to come back.
5. Rebuild from a known-good lockfile and clear package caches.

**Example: did the March 2026 Axios attack reach you?** Both bad versions pulled in the same extra package, so search for that:

```bash
grep -n 'plain-crypto-js' package-lock.json yarn.lock pnpm-lock.yaml 2>/dev/null
```

## Attacks worth knowing

| Date | Attack | What happened |
| :--- | :--- | :--- |
| Aug 2026 | [ChainDrop](https://www.microsoft.com/security/blog/chaindrop-supply-chain-compromise) | A Mini Shai-Hulud variant hit more than 400 npm packages through a preinstall script |
| Jun 2026 | [Hades](https://thehackernews.com/2026/06/hades-pypi-attack-19-packages-poisoned.html) | 19 PyPI packages ran a credential stealer when Python started, with no import needed |
| Jun 2026 | [Miasma](https://www.wiz.io/blog/miasma-supply-chain-attack-targeting-redhat-npm-packages) | At least 32 Red Hat npm releases were trojanized through a compromised employee GitHub account |
| May 2026 | [Mini Shai-Hulud](https://www.bleepingcomputer.com/news/security/new-shai-hulud-malware-wave-compromises-600-npm-packages/) | 639 malicious versions across 323 npm packages in about an hour |
| Mar 2026 | [Axios](https://github.com/axios/axios/issues/10636) | A hijacked maintainer account published two trojanized versions, live for about three hours |
| Nov 2025 | [Shai-Hulud 2.0](https://securitylabs.datadoghq.com/articles/shai-hulud-2.0-npm-worm/) | A self-spreading worm reached 796 npm packages |
| Mar 2024 | [xz Utils](https://www.openwall.com/lists/oss-security/2024/03/29/4) | A long-trusted maintainer slipped a backdoor into versions 5.6.0 and 5.6.1 |

## Reference

- [pnpm: mitigating supply chain attacks](https://pnpm.io/supply-chain-security)
- [uv settings](https://docs.astral.sh/uv/reference/settings/)
- [Unit 42: npm threat landscape](https://unit42.paloaltonetworks.com/monitoring-npm-supply-chain-attacks/)
