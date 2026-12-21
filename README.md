# offprint-public

## What it does and who uses it

Distribution files for **Offprint**, an internally built Chrome extension used at Method
Communications. This repository exists for one reason: Chrome fetches an extension and its update
manifest anonymously, so those two files have to sit somewhere publicly readable.

There is no source tree here, only the signed bundle and the manifest Chrome polls. Like any Chrome
extension, the bundle carries its own JavaScript, so anyone can unpack it and read exactly what runs.

| File | What it is |
|---|---|
| `update.xml` | The Chrome update manifest. It names the extension ID, the current version and the `.crx` to fetch |
| `offprint-1.2.1.crx` | The signed extension, current version |
| `offprint-1.2.0.crx` | The previous version, kept so its URL keeps working |

What Offprint does: it turns an article page into a clean reading view, with the title, byline, body
text and images on a plain background, a light/dark toggle and a print button. It runs entirely on
the device. It requests three permissions (`activeTab`, `scripting`, `storage`), makes no network
requests of its own, and contains no analytics or telemetry of any kind. Chrome shows no permission
warning for it, which you can verify yourself (see "Run").

Who uses these files: Chrome on Method-managed devices, which installs and updates Offprint from them
by enterprise policy. People never need to open this repository to use the extension.

Scope: published for distribution to Method-managed devices. Not intended for general use, and
offered without support or warranty. If you found this looking for a reader extension, Firefox has
Reader View built in.

Third-party code: Mozilla Readability 0.6.0, vendored unmodified, **Apache License 2.0**. The licence
text and full attribution ship inside the bundle at `vendor/readability-LICENSE.md` and
`THIRD_PARTY_NOTICES.md`.

## How it connects to other repos

None. The extension and these files call no service. Chrome reads `update.xml` from
`https://raw.githubusercontent.com/Method-Communications/offprint-public/main/update.xml` and fetches
the `.crx` that `update.xml` names from the same place. The bundle is built and signed outside this
repository and committed here only to be served.

## Run

There is nothing to run. To read what the bundle contains, from a clone of this repository (needs
`git` and `unzip`):

```bash
unzip -l offprint-1.2.1.crx                  # list the files in the bundle
unzip -p offprint-1.2.1.crx manifest.json    # print its manifest: permissions, version, shortcut
```

`unzip` warns about extra bytes at the start of the file. That is the CRX signature header, and the
files after it read normally.

To confirm that a copy you were given is the published one, compare its hash with the file here:

```bash
shasum -a 256 offprint-1.2.1.crx
```

How to tell the published files work: the update manifest answers without signing in, and names the
current version:

```bash
curl -s https://raw.githubusercontent.com/Method-Communications/offprint-public/main/update.xml
```

On a managed Mac or PC, `chrome://extensions` lists Offprint at that version once Chrome has polled.

## Test

There are no automated tests. Before publishing, check by hand that:

1. The `version` in `update.xml` matches the `version` in the new bundle's `manifest.json` and the
   number in its file name.
2. The `codebase` in `update.xml` points at the new `.crx` file on `main`.
3. The `appid` in `update.xml` is unchanged, and the new bundle was signed with the same key as every
   earlier one, so its own extension ID is that `appid`. An unchanged `update.xml` does not prove
   this: a bundle signed with another key has another ID, and Chrome refuses it as an update. The
   same holds for a rollback build.

No CI runs on pull requests apart from Dependabot's auto-merge workflow for its own update PRs.

## Deploy

Publishing a version is a commit to `main`: add the new `.crx` and the `update.xml` that names it, in
the same commit. Nothing else deploys. `raw.githubusercontent.com` caches each file for up to five
minutes, so a new version can take that long to appear, and Chrome picks it up on its own update
poll, which runs every few hours.

To roll back: Chrome only installs a version higher than the one it has, so pointing `update.xml` at
an older file does not downgrade anyone. Publish the earlier code again under a new, higher version
number.

## Secrets and config

None. This repository holds no secrets and must never hold the extension's signing key. The only
configuration is `update.xml` itself: the extension ID (`appid`), the bundle URL (`codebase`) and the
current `version`.

## One-off scripts

None.
