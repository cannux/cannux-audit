# Cannux Audit Ledger Specification

**Version:** 0.1 (draft)
**Status:** Draft for discussion. Not yet used for real entries.
**Format identifier:** `cannux-ledger/0.1`

*[Français plus bas](#spécification-du-registre-daudit-de-cannux)*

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

Each reviewer must also be listed as a reviewer or maintainer in [`MAINTAINERS.md`](https://github.com/cannux/.github/blob/main/MAINTAINERS.md). Changes to `allowed_signers` require a maintainer's approval (see `CODEOWNERS`), and must be made in their own pull request: entries in a pull request are verified against the `allowed_signers` already on `main`, so a pull request cannot register a key and use it in the same change.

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

`cannux-ledger new` ([`cannux-ledger`](https://github.com/cannux/cannux-ledger)) does these steps for you, and `cannux-ledger verify` does the checks in section 6. They are listed here so that anyone can do and check them by hand.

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

An entry **applies** to a file of the same `package` and `path`, in any version, only while the file's current SHA-256 equals the entry's `sha256`. A file that is unchanged in a new version therefore keeps its review; a changed file does not.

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

---

# Spécification du registre d'audit de Cannux

**Version :** 0.1 (ébauche)
**État :** Ébauche soumise à la discussion. Pas encore utilisée pour de vraies entrées.
**Identifiant de format :** `cannux-ledger/0.1`

*En cas de divergence entre les versions anglaise et française, la version anglaise fait foi jusqu'à ce que la spécification soit stabilisée.*

Le présent document définit le format du registre d'audit de Cannux : le contenu d'une entrée, l'endroit où elle est conservée, les octets exacts qui sont signés et la façon de vérifier une entrée. C'est le document de référence du [guide de l'examinateur](REVIEWER-GUIDE.md#guide-de-lexaminateur). En cas de contradiction entre les deux, le présent document l'emporte.

Les termes **doit**, **ne doit pas**, **devrait** et **peut** sont employés au sens de la [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119) (*must*, *must not*, *should*, *may*).

## 1. Principes

- **Le contenu, pas les noms.** Une entrée est liée à l'empreinte SHA-256 des octets exacts examinés. Si un fichier change, son empreinte change et l'entrée ne s'applique plus.
- **Une personne, une signature.** Chaque entrée est signée par l'examinateur qui a fait le travail, avec sa propre clé inscrite.
- **Ajout seulement.** Une entrée signée n'est jamais modifiée ni supprimée après la fusion. Les corrections sont de nouvelles entrées.
- **Vérifiable avec des outils standard.** Une entrée peut être vérifiée avec `sha256sum` et `ssh-keygen` seulement, sans aucun logiciel de Cannux.

## 2. Ce qui est examiné

L'objet examiné est un seul fichier d'un **paquet source** Debian, dans une version précise, tel que décompressé à partir du miroir de sources de Cannux avec `dpkg-source -x` (ou l'arborescence `dgit` équivalente, qui doit produire des fichiers identiques).

- `path` est le chemin du fichier par rapport à la racine de l'arborescence source décompressée, avec `/` comme séparateur, sans `./` ni `/` au début.
- L'empreinte est le SHA-256 des octets bruts du fichier, tels que décompressés. Aucune normalisation des fins de ligne ou de l'encodage n'est appliquée.

Les différences entre une archive publiée et le dépôt source en amont sont vérifiées séparément par des outils automatisés (voir [`cannux-ledger`](https://github.com/cannux/cannux-ledger)) et consignées dans leurs propres entrées.

## 3. Emplacement des entrées

Chaque entrée est un fichier :

```
ledger/<paquet>/<répertoire-version>/<sha256>-<examinateur>.entry
```

- `<paquet>` est le nom du paquet source Debian, par exemple `openssh`.
- `<répertoire-version>` est la version Debian dans laquelle chaque `:` (séparateur d'époque) est remplacé par `_`. Les versions Debian ne contiennent jamais de `_` : ce remplacement est donc sans ambiguïté, et les chemins restent valides sous Windows. Exemple : `1:10.0p1-7` devient `1_10.0p1-7`.
- `<sha256>` est l'empreinte SHA-256 complète du fichier examiné, en hexadécimal minuscule.
- `<examinateur>` est l'identifiant de l'examinateur (section 4.2).

Le même contenu examiné par deux examinateurs donne deux entrées. Un examinateur qui examine de nouveau le même contenu (par exemple pour corriger une entrée) ajoute un suffixe : `<sha256>-<examinateur>-2.entry`, `-3`, et ainsi de suite.

## 4. Format d'une entrée

Une entrée est un fichier texte UTF-8 avec des fins de ligne Unix (`LF`), sans indicateur d'ordre des octets (BOM), et qui se termine par un saut de ligne. Ses champs apparaissent **exactement dans cet ordre**, un par ligne sous la forme `nom: valeur`, suivis du bloc des notes et du bloc de la signature.

```
format: cannux-ledger/0.1
package: <nom du paquet source>
version: <version Debian>
path: <chemin dans l'arborescence source>
sha256: <64 caractères hexadécimaux minuscules>
tier: <tier-0 | tier-1 | tier-2 | tier-3 | tier-4>
verdict: <pass | concern | fail>
scope: <full | delta | automated>
base-sha256: <64 caractères hexadécimaux, ou « none »>
reviewer: <identifiant de l'examinateur>
reviewer-key: <empreinte de clé SHA256:...>
date: <AAAA-MM-JJ>
supersedes: <nom de fichier d'une entrée, ou « none »>
notes: |
  <texte libre, chaque ligne en retrait de deux espaces>
signature: |
  <signature SSH, chaque ligne en retrait de deux espaces>
```

Les noms de champs et leurs valeurs fixes restent en anglais. La disposition est un sous-ensemble strict de YAML, de sorte que les outils YAML standard peuvent lire une entrée, mais les entrées **doivent** être rédigées exactement selon cette disposition pour que les octets signés soient bien définis (section 5).

### 4.1 Champs

| Champ | Valeur exigée |
| --- | --- |
| `format` | `cannux-ledger/0.1` |
| `package` | Nom du paquet source Debian |
| `version` | Version Debian complète, avec l'époque s'il y a lieu, p. ex. `1:10.0p1-7` |
| `path` | Selon la section 2 |
| `sha256` | SHA-256 du fichier examiné, en hexadécimal minuscule |
| `tier` | Le niveau d'audit du paquet, de `tier-0` à `tier-4` |
| `verdict` | `pass`, `concern` ou `fail`, au sens du guide de l'examinateur |
| `scope` | `full`, `delta` ou `automated`, au sens du guide de l'examinateur |
| `base-sha256` | Pour `delta` : le SHA-256 de la version déjà examinée du fichier, à laquelle cet examen l'a comparé. Sinon `none` |
| `reviewer` | L'identifiant de l'examinateur (4.2) |
| `reviewer-key` | L'empreinte de la clé de signature, telle qu'affichée par `ssh-keygen -lf cle.pub`, p. ex. `SHA256:abc...` |
| `date` | La date à laquelle l'examen a été terminé, en UTC |
| `supersedes` | Pour une correction : le nom de fichier de l'entrée corrigée. Sinon `none` |
| `notes` | Ce qui a été vérifié, à quoi le fichier a été comparé, ce qui a été trouvé (avec l'emplacement) et les limites de l'examen. Ne doit contenir ni instructions d'exploitation ni valeurs secrètes |
| `signature` | La signature SSH définie à la section 5 |

Les valeurs des champs d'une seule ligne **ne doivent pas** contenir d'espaces, de tabulations ou de sauts de ligne au début ou à la fin.

### 4.2 Identifiant et clé de l'examinateur

L'identifiant de l'examinateur est son nom d'utilisateur GitHub en minuscules, sans `@`, p. ex. `torvos`.

Les examinateurs inscrits et leurs clés publiques de signature figurent dans [`reviewers/allowed_signers`](reviewers/allowed_signers), au format `allowed_signers` d'OpenSSH, limités à l'espace de noms du registre :

```
torvos namespaces="cannux-ledger@cannux.ca" ssh-ed25519 AAAA...
```

Chaque examinateur doit aussi figurer comme examinateur ou responsable dans [`MAINTAINERS.md`](https://github.com/cannux/.github/blob/main/MAINTAINERS.md). Toute modification de `allowed_signers` exige l'approbation d'un responsable (voir `CODEOWNERS`) et doit faire l'objet de sa propre demande de tirage : les entrées d'une demande de tirage sont vérifiées par rapport au fichier `allowed_signers` déjà présent sur `main`, de sorte qu'une demande de tirage ne peut pas inscrire une clé et l'utiliser dans le même changement.

Seules les clés de signature SSH sont prises en charge dans la version 0.1. Les clés `ssh-ed25519` sont recommandées. Les clés conservées sur un jeton matériel (`sk-ssh-ed25519@openssh.com`) sont acceptées.

## 5. Signature

### 5.1 Octets signés

La **charge signée** comprend tous les octets du fichier de l'entrée, depuis le début du fichier jusqu'au saut de ligne qui termine la dernière ligne du bloc `notes` inclusivement, c'est-à-dire tout ce qui précède la ligne `signature: |`.

La signature couvre donc tous les champs et les notes, mais pas elle-même.

### 5.2 Créer la signature

1. Rédigez l'entrée avec tous ses champs et ses notes, en terminant par le bloc des notes, et enregistrez-la sous `payload.txt`.
2. Signez-la avec l'espace de noms du registre :

   ```sh
   ssh-keygen -Y sign -f ~/.ssh/id_ed25519 -n cannux-ledger@cannux.ca payload.txt
   ```

   Cela crée `payload.txt.sig`, qui commence par `-----BEGIN SSH SIGNATURE-----`.
3. Ajoutez la ligne `signature: |`, puis chaque ligne de `payload.txt.sig` en retrait de deux espaces, puis un saut de ligne final.

L'espace de noms `cannux-ledger@cannux.ca` **doit** être utilisé. Il empêche qu'une signature du registre soit réutilisée comme signature de validation git, et l'inverse.

`cannux-ledger new` ([`cannux-ledger`](https://github.com/cannux/cannux-ledger)) effectue ces étapes pour vous, et `cannux-ledger verify` effectue les vérifications de la section 6. Elles sont décrites ici pour que n'importe qui puisse les faire et les vérifier à la main.

## 6. Vérifier une entrée

Une entrée est **valide** seulement si chaque étape réussit :

1. Le nom du fichier respecte la section 3, et ses parties `<sha256>` et `<examinateur>` correspondent aux champs `sha256` et `reviewer`.
2. Le fichier respecte exactement la disposition de la section 4, et chaque champ contient une valeur permise.
3. L'examinateur (`reviewer`) figure dans `reviewers/allowed_signers`, et `reviewer-key` correspond à l'empreinte de cette clé.
4. La signature est valide pour la charge signée :

   ```sh
   # payload.txt : l'entrée jusqu'à la ligne « signature: | » exclusivement
   # entry.sig :   le bloc de signature, sans le retrait de deux espaces
   ssh-keygen -Y verify -f reviewers/allowed_signers \
     -I <examinateur> -n cannux-ledger@cannux.ca \
     -s entry.sig < payload.txt
   ```

5. L'entrée a été ajoutée par une validation signée par la même personne, au moyen d'une demande de tirage approuvée par un responsable.

Une entrée qui échoue à l'une de ces étapes est ignorée, et la vérification d'intégration continue de ce dépôt la rejette.

## 7. État d'examen d'un fichier

Une entrée **s'applique** à un fichier du même `package` et du même `path`, dans n'importe quelle version, seulement tant que le SHA-256 actuel du fichier est égal au `sha256` de l'entrée. Un fichier inchangé dans une nouvelle version conserve donc son examen; un fichier modifié, non.

Pour un contenu de fichier donné, l'état est établi à partir de toutes les entrées valides qui s'appliquent et qui ne sont pas remplacées :

| État | Condition |
| --- | --- |
| **fail** (échec) | Au moins une entrée a le verdict `fail` |
| **concern** (préoccupation) | Aucun `fail`, et au moins une entrée a le verdict `concern` |
| **reviewed** (examiné) | Aucun `fail` ni `concern`, et au moins une entrée `full` avec le verdict `pass`, ou une entrée `delta` avec le verdict `pass` dont le contenu `base-sha256` est lui-même **examiné** |
| **scanned** (analysé) | Seulement des entrées `automated`, toutes `pass` |
| **unreviewed** (non examiné) | Aucune entrée qui s'applique |

Des entrées `automated` seules ne rendent jamais un fichier **examiné**. L'avancement d'un paquet est la proportion de ses fichiers qui sont **examinés**.

## 8. Corrections et retraits

- **Avant la fusion :** corrigez l'entrée et signez-la de nouveau.
- **Après la fusion :** ajoutez une nouvelle entrée avec le même `sha256`, dont le champ `supersedes` contient le nom de fichier de l'ancienne entrée, et dont les notes expliquent la correction. Seul l'examinateur d'origine ou un responsable peut remplacer une entrée. L'entrée remplacée demeure dans le registre.
- **Retrait :** pour retirer un examen sans le remplacer, ajoutez une entrée de remplacement avec le verdict `concern`, la même portée que l'original et des notes qui expliquent pourquoi.

## 9. Constatations privées

Les constatations qui doivent passer par la [politique de sécurité](https://github.com/cannux/.github/blob/main/SECURITY.md#politique-de-sécurité) ne sont pas consignées au registre public tant qu'une correction n'a pas été publiée. L'entrée est ensuite ajoutée avec la date réelle de l'examen, et ses notes indiquent quand la constatation a été signalée et corrigée.

## 10. Questions ouvertes pour la version 0.2

- Des entrées groupées couvrant, sous une seule signature, de nombreux fichiers inchangés, pour que les gros paquets restent gérables.
- La prise en charge éventuelle de signatures OpenPGP et post-quantiques en plus de SSH.
- Un index signé du registre, pour qu'un vérificateur puisse détecter des entrées supprimées sans dépendre de l'historique git.

Discutez des changements dans la [catégorie Audit](https://github.com/cannux/cannux/discussions) avant d'ouvrir une demande de tirage. Les modifications de la présente spécification sont des décisions importantes au sens de [`GOVERNANCE.md`](https://github.com/cannux/.github/blob/main/GOVERNANCE.md#gouvernance-de-cannux).
