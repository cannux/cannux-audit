# Cannux Audit Ledger Specification

**Version:** 0.1 (draft)
**Status:** Draft for discussion. Not yet used for real entries.
**Format identifier:** `cannux-ledger/0.1`

*French translation to follow. Traduction française à venir.*

This document defines the format of the Cannux audit ledger: what a ledger entry contains, where it is stored, exactly which bytes are signed, and how an entry is verified. It is the authority referred to by the [reviewer guide](REVIEWER-GUIDE.md). If the two disagree, this document wins.

The key words **must**, **must not**, **should** and **may** are used as in [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119).

## 1. Principles

- **Content, not names.** An entry is bound to the SHA-256 hash of the exact bytes reviewed. If a file changes, its hash changes, and the entry no longer applies.
- **One person, one signature.** Every entry is signed by the reviewer who did the work, with their own registered key.
- **Append-only.** Signed entries are never edited or deleted after merge. Corrections are new entries.
- **Verifiable with standard tools.** An entry can be checked with `sha256sum` and `ssh-keygen` alone, without any Cannux software.

## 2. What is reviewed

The reviewed object is a single file from a Debian **source package**, at a specific version, as unpacked from the Cannux source mirror with `dpkg-source -x` (or the equivalent `dgit` tree, which must produce identical files).

- `path` is the file's path relative to the root of the unpacked source tree, using `/` as the separator, with no leading `./` or `/`.
- The hash is the SHA-256 of the file's raw bytes, exactly as unpacked. No normalisation of line endings or encoding is applied.

Differences between a release tarball and the upstream source repository are checked separately by automated tools (see [`cannux-ledger`](https://github.com/cannux/cannux-ledger)) and recorded as their own entries.

## 3. Where entries are stored

Each entry is one file:

```
ledger/<package>/<version-dir>/<sha256>-<reviewer>.entry
```

- `<package>` is the Debian source package name, for example `openssh`.
- `<version-dir>` is the Debian version with every `:` (epoch separator) replaced by `_`. Debian versions never contain `_`, so this is unambiguous, and it keeps paths valid on Windows. Example: `1:10.0p1-7` becomes `1_10.0p1-7`.
- `<sha256>` is the full lowercase hex SHA-256 of the reviewed file.
- `<reviewer>` is the reviewer's identifier (section 4.2).

The same file content reviewed by two reviewers produces two entries. A reviewer who reviews the same content again (for example to correct an entry) uses a suffix: `<sha256>-<reviewer>-2.entry`, `-3`, and so on.

## 4. Entry format

An entry is a UTF-8 text file with Unix line endings (`LF`), no byte order mark, and a final newline. Its fields appear **in exactly this order**, one per line as `name: value`, followed by the notes block and the signature block.

```
format: cannux-ledger/0.1
package: <source package name>
version: <Debian version>
path: <path within the source tree>
sha256: <64 lowercase hex characters>
tier: <tier-0 | tier-1 | tier-2 | tier-3 | tier-4>
verdict: <pass | concern | fail>
scope: <full | delta | automated>
base-sha256: <64 hex characters, or "none">
reviewer: <reviewer identifier>
reviewer-key: <SHA256:... key fingerprint>
date: <YYYY-MM-DD>
supersedes: <entry file name, or "none">
notes: |
  <free text, every line indented by two spaces>
signature: |
  <SSH signature, every line indented by two spaces>
```

The layout is a strict subset of YAML, so standard YAML tools can read an entry, but entries **must** be written in exactly this layout so the signed bytes are well defined (section 5).

### 4.1 Fields

| Field | Required value |
| --- | --- |
| `format` | `cannux-ledger/0.1` |
| `package` | Debian source package name |
| `version` | Full Debian version, including any epoch, e.g. `1:10.0p1-7` |
| `path` | As defined in section 2 |
| `sha256` | SHA-256 of the reviewed file, lowercase hex |
| `tier` | The package's audit tier, `tier-0` to `tier-4` |
| `verdict` | `pass`, `concern` or `fail`, as defined in the reviewer guide |
| `scope` | `full`, `delta` or `automated`, as defined in the reviewer guide |
| `base-sha256` | For `delta`: the SHA-256 of the previously reviewed version of the file that this review compared against. Otherwise `none` |
| `reviewer` | The reviewer identifier (4.2) |
| `reviewer-key` | Fingerprint of the signing key, as printed by `ssh-keygen -lf key.pub`, e.g. `SHA256:abc...` |
| `date` | Date the review was completed, in UTC |
| `supersedes` | For a correction: the file name of the entry being corrected. Otherwise `none` |
| `notes` | What was checked, what it was compared against, what was found (with locations), and the limits of the review. Must not contain exploit instructions or secret values |
| `signature` | The SSH signature defined in section 5 |

Values on single-line fields **must not** contain leading or trailing spaces, tabs or line breaks.

### 4.2 Reviewer identifier and key

The reviewer identifier is the reviewer's GitHub username in lowercase, without `@`, e.g. `torvos`.

Registered reviewers and their public signing keys are listed in [`reviewers/allowed_signers`](reviewers/allowed_signers), in the OpenSSH `allowed_signers` format, restricted to the ledger namespace:

```
torvos namespaces="cannux-ledger@cannux.ca" ssh-ed25519 AAAA...
```

Each reviewer must also be listed as a reviewer or maintainer in [`MAINTAINERS.md`](https://github.com/cannux/.github/blob/main/MAINTAINERS.md). Changes to `allowed_signers` require a maintainer's approval (see `CODEOWNERS`).

Only SSH signing keys are supported in version 0.1. `ssh-ed25519` keys are recommended. Hardware-backed keys (`sk-ssh-ed25519@openssh.com`) are accepted.

## 5. Signing

### 5.1 Signed bytes

The **signed payload** is every byte of the entry file from the start of the file up to and including the line feed that ends the last line of the `notes` block, that is, everything before the line `signature: |`.

The signature therefore covers every field and the notes, but not itself.

### 5.2 Creating the signature

1. Write the entry with every field and the notes, ending with the notes block, saved as `payload.txt`.
2. Sign it with the ledger namespace:

   ```sh
   ssh-keygen -Y sign -f ~/.ssh/id_ed25519 -n cannux-ledger@cannux.ca payload.txt
   ```

   This creates `payload.txt.sig`, beginning `-----BEGIN SSH SIGNATURE-----`.
3. Append the line `signature: |`, then each line of `payload.txt.sig` indented by two spaces, then a final newline.

The namespace `cannux-ledger@cannux.ca` **must** be used. It prevents a ledger signature from being reused as a git commit signature, and the reverse.

[`cannux-ledger`](https://github.com/cannux/cannux-ledger) will automate these steps. They are listed here so that anyone can do and check them by hand.

## 6. Verifying an entry

An entry is **valid** only if every step passes:

1. The file name matches section 3, and its `<sha256>` and `<reviewer>` parts match the `sha256` and `reviewer` fields.
2. The file follows the layout in section 4 exactly, and every field holds an allowed value.
3. The `reviewer` is listed in `reviewers/allowed_signers`, and `reviewer-key` matches the fingerprint of that key.
4. The signature verifies over the signed payload:

   ```sh
   # payload.txt: the entry up to (not including) "signature: |"
   # entry.sig:   the signature block with the two-space indent removed
   ssh-keygen -Y verify -f reviewers/allowed_signers \
     -I <reviewer> -n cannux-ledger@cannux.ca \
     -s entry.sig < payload.txt
   ```

5. The entry was added in a signed commit by the same person, through a pull request approved by a maintainer.

An entry that fails any step is ignored, and the CI check on this repository rejects it.

## 7. Review status of a file

An entry **applies** to a file only while the file's current SHA-256 equals the entry's `sha256`.

For a given file content, the status is worked out from all valid entries that apply and are not superseded:

| Status | Condition |
| --- | --- |
| **fail** | At least one entry has verdict `fail` |
| **concern** | No `fail`, and at least one entry has verdict `concern` |
| **reviewed** | No `fail` or `concern`, and at least one `full` entry with verdict `pass`, or a `delta` entry with verdict `pass` whose `base-sha256` content is itself **reviewed** |
| **scanned** | Only `automated` entries, all `pass` |
| **unreviewed** | No applicable entries |

`automated` entries alone never make a file **reviewed**. A package's progress is the share of its files that are **reviewed**.

## 8. Corrections and withdrawals

- **Before merge:** fix the entry and sign it again.
- **After merge:** add a new entry with the same `sha256`, `supersedes` set to the old entry's file name, and notes explaining the correction. Only the original reviewer or a maintainer may supersede an entry. The superseded entry stays in the ledger.
- **Withdrawal:** to withdraw a review without replacing it, add a superseding entry with verdict `concern`, scope matching the original, and notes explaining why.

## 9. Private findings

Findings that must go through the [security policy](https://github.com/cannux/.github/blob/main/SECURITY.md) are not recorded in the public ledger until a fix has shipped. The entry is then added with its real review date, and its notes state when the finding was reported and fixed.

## 10. Open questions for version 0.2

- Batch entries covering many unchanged files in one signature, to make large packages practical.
- Whether to support OpenPGP and post-quantum signatures alongside SSH.
- A signed index of the ledger, so a verifier can detect removed entries without relying on git history.

Discuss changes in the [Audit category](https://github.com/cannux/cannux/discussions) before opening a pull request. Changes to this specification are significant decisions under [`GOVERNANCE.md`](https://github.com/cannux/.github/blob/main/GOVERNANCE.md).
