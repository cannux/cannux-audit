# Reviewer guide

[Français plus bas](#guide-de-lexaminateur)

This guide explains how to review code for the Cannux audit ledger: what to look for, how to record a finding, how to sign a ledger entry, and when a finding must go through the [security policy](https://github.com/cannux/.github/blob/main/SECURITY.md) instead of the public ledger.

A review is tied to the SHA-256 hash of the exact file contents reviewed, not to a file name. If a file changes, its hash changes and the old entry no longer applies: the new contents are unreviewed until someone reviews them and records a new entry.

The ledger format itself is defined in `SPEC.md`. `SPEC.md` is the authority for the entry fields, the exact bytes that are signed, and the signature format. If this guide and `SPEC.md` ever disagree, follow `SPEC.md` and open an issue to fix this guide.

## Before you review

- You must be a registered reviewer: your name and signing key must be listed in [`MAINTAINERS.md`](https://github.com/cannux/.github/blob/main/MAINTAINERS.md). Ledger entries are only accepted from registered reviewers.
- Set up a signing key and add it to GitHub as a signing key, as described in the [contributing guide](https://github.com/cannux/.github/blob/main/CONTRIBUTING.md). Abbreviated version for SSH signing:

  ```sh
  git config --global gpg.format ssh
  git config --global user.signingkey ~/.ssh/id_ed25519.pub
  git config --global commit.gpgsign true
  ```

- Read `SPEC.md`, the [security policy](https://github.com/cannux/.github/blob/main/SECURITY.md), and the [contributing guide](https://github.com/cannux/.github/blob/main/CONTRIBUTING.md). Everyone taking part is expected to follow the [code of conduct](https://github.com/cannux/.github/blob/main/CODE_OF_CONDUCT.md).
- Review work starts with the trust root (Tier 0): the compiler toolchain, core libraries, package manager, kernel and bootloader. Tier 1 (for example OpenSSH, OpenSSL, sudo, systemd, `ca-certificates`, NTP and DNS) comes after.

## What to look for

This is a trust audit, not a style review. Do not record personal style preferences as findings. Focus on whether the code does what it claims to do, and nothing else.

### Provenance and integrity

- Confirm the package, version and file path, and compute the hash yourself (see "How to record a finding" below). Never copy a hash from somewhere else without checking it against the bytes you reviewed.
- Compare the file against the upstream source for that exact version. Explain every difference: patches, vendored code, and generated files should have a visible reason.
- A difference between a release tarball and upstream source, with no explanation, is a finding.
- Look for binary blobs with no matching source, obfuscated code, or generated code that hides what will actually run.

### Unexpected behaviour

- Unexpected network connections, hardcoded IP addresses, hostnames or URLs, telemetry, or downloads at build time or at runtime.
- Build scripts, install scripts and maintainer scripts that do more than their stated job, run unexplained commands, or modify the system outside the package's own scope.
- Code that contacts outside servers, changes security settings, or otherwise introduces outside control or hidden behaviour.

### Security-sensitive code

- Parsing of untrusted input, and places where a mistake could allow command, path or argument injection, memory corruption, or unsafe handling of lengths and bounds.
- Authentication and authorisation checks, and privilege boundaries: `setuid`/`setgid` files, sudo or polkit rules, file permissions, and temporary files.
- Cryptography: weak or home-made algorithms, misuse of cryptographic libraries, and insecure generation of keys or randomness.
- Hardcoded credentials, tokens or keys, secrets written to logs, and error handling that fails open (grants access when a check fails) instead of failing closed.
- Disabled or weakened tests and security checks, and build flags that turn protections off.

If you cannot verify something, say so in the notes and let the verdict reflect the uncertainty. An honest "concern" is better than a "pass" you cannot support. Never copy a real secret value into your notes.

## Verdicts and scope

Each entry carries one verdict and one scope, using the values defined in `SPEC.md`:

| Verdict (`pass` / `concern` / `fail`) | Meaning |
| --- | --- |
| `pass` | Within the stated scope, nothing was found that reduces trust in this file. The limits of the scope belong in the notes. |
| `concern` | Something was found, or could not be verified, that users or maintainers should know about. Say what it is and how much it matters. |
| `fail` | This file, as it stands, should not be trusted. Say why, in plain language. |

| Scope (`full` / `delta` / `automated`) | Meaning |
| --- | --- |
| `full` | The whole file was reviewed. |
| `delta` | Only the changes since a previously reviewed version or hash were reviewed. |
| `automated` | Only automated tooling was run; nobody read the code by hand. Name the tooling and its limits in the notes. |

The scope must match the work you actually did. Never record a `delta` or `automated` review as `full`, and never sign an entry for work you did not do.

## Public ledger or private report first?

This is the most important decision in a review. Publishing a detail can hand an attacker a working recipe.

**Report privately first, through the security policy, if:**

- you found an exploitable vulnerability that is not yet publicly known or fixed;
- the issue involves credentials, tokens, keys or other secrets;
- you suspect a backdoor or hidden behaviour that gives outside control;
- describing the problem publicly would include a proof of concept, exploit steps, or other detail that helps an attacker use it.

In that case: stop, and do not open a public issue, pull request, commit or ledger entry describing the problem. Report it privately instead (see below). Once a fix ships, the finding is recorded in the public ledger, as the security policy describes.

**Record it in the public ledger if:**

- it is a general concern, a hardening gap, or a code weakness with no usable exploit detail;
- the issue is already fixed or already publicly disclosed;
- it is a provenance or transparency problem (for example an unexplained difference from upstream) with no exploit detail attached.

If you are not sure which side a finding falls on, treat it as private first and ask the maintainers through the private report.

### How to report privately

Do not report security vulnerabilities through public issues, discussions or pull requests. Report privately following the reporting steps in the [security policy](https://github.com/cannux/.github/blob/main/SECURITY.md#reporting-a-vulnerability), which is the single source for how to report (including the preferred private channel, what to include, and disclosure timing) and for reporting problems in Debian or upstream software. Follow that policy rather than any summary here, so the steps cannot drift apart.

## How to record a finding

1. **Identify the exact object.** Note the package, version and file path. Compute the hash of the file you reviewed and keep it for the entry:

   ```sh
   sha256sum path/to/file
   ```

   Recompute the hash whenever you re-check the file: the entry must point at the exact bytes you reviewed.

2. **Decide public or private first**, using the section above, before you write anything public.

3. **Fill in the entry** with the fields defined in `SPEC.md`: package, version, file path, SHA-256, verdict, scope, reviewer, date, notes and signature. Add a new entry for each file and version you review. Do not edit another reviewer's signed entries, and do not rewrite ledger history.

4. **Write the notes.** State what you checked, what you compared the file against, and what you found, with a location a second reviewer can find (for example a function name or a line number in this version). State the impact in plain language, and state the limits: what the scope did not cover, and what you could not verify. Public notes must not contain exploit instructions or secret values.

5. **Choose the verdict and scope** that match your evidence and the work you actually did.

6. **Sign the entry, verify it, and submit it** as described in the next section.

An entry, in outline only (use the exact format from `SPEC.md`; the placeholders below are not a valid entry):

```text
package: <package name>
version: <package version>
file: <file path>
sha256: <64 hex characters>
verdict: <pass, concern or fail>
scope: <full, delta or automated>
reviewer: <your name, as listed in MAINTAINERS.md>
date: <YYYY-MM-DD>
notes: <what was checked, what was found, and the limits of the review>
signature: <your signature over this entry, as defined in SPEC.md>
```

## How to sign a ledger entry

- Sign only entries for reviews you personally carried out, and only with your own registered signing key. Never sign with someone else's key, and never share your private key.
- Produce the signature exactly as `SPEC.md` defines it: sign the same fields, in the same form, that a verifier will check, and place the result in the `signature` field. Do not invent your own serialization. If the signing procedure in `SPEC.md` is unclear or not yet available, ask the maintainers before submitting an entry.
- Check the entry before you submit: recompute the file's SHA-256 and confirm it matches the entry; confirm the verdict and scope match your notes; name and date are yours; and the signature verifies against the key listed for you in [`MAINTAINERS.md`](https://github.com/cannux/.github/blob/main/MAINTAINERS.md).
- Signing a commit is separate from signing the entry, and both are required. Commit with a signed commit and a sign-off, as the [contributing guide](https://github.com/cannux/.github/blob/main/CONTRIBUTING.md) requires:

  ```sh
  git add <ledger entry files>
  git commit -S -s -m "Record review of <package> <version>: <verdict>"
  ```

- Open a pull request against `main` describing the package, version, scope and verdict, and, for private findings, only that a private report was made (no details). Changes to the audit ledger always need a maintainer's approval before merging, so wait for a maintainer review.

### Correcting an entry

- **Before merge:** fix the entry in your pull request and sign it again. Any change to a signed entry makes the old signature invalid.
- **After merge:** do not silently edit a signed entry. Open a pull request that adds a correcting entry and explains the correction, so the history stays verifiable.
- **When the file changes:** the old entry stops applying on its own, because its hash no longer matches. The new contents need a new review and a new entry.

## Quick checklist

Before submitting, confirm that:

- [ ] the hash in the entry is the SHA-256 of the exact file stated in the entry;
- [ ] the verdict and scope match the work you actually did, and the notes state the limits of the review;
- [ ] anything exploitable, secret, or not yet fixed was reported privately first, with nothing about it in public;
- [ ] the public notes contain no exploit instructions and no secret values;
- [ ] the entry is signed with your own registered key, and the signature verifies;
- [ ] the commit is signed and carries a sign-off, and a maintainer has approved the pull request.

---

## Guide de l'examinateur

Le présent guide s'adresse aux examinateurs de Cannux. Il explique quoi chercher pendant un examen, comment consigner une constatation, comment signer une entrée au registre, et dans quels cas une constatation doit passer par la [politique de sécurité](https://github.com/cannux/.github/blob/main/SECURITY.md) plutôt que par le registre public.

Un examen est lié à l'empreinte SHA-256 du contenu exact du fichier examiné, et non à un nom de fichier. Si un fichier change, son empreinte change et l'ancienne entrée ne s'applique plus : le nouveau contenu est non examiné tant qu'une personne ne l'a pas examiné et n'a pas consigné une nouvelle entrée.

Le format du registre est défini dans `SPEC.md`. C'est `SPEC.md` qui fait autorité pour les champs d'une entrée, les octets exacts qui sont signés et le format de la signature. Si le présent guide et `SPEC.md` se contredisent, suivez `SPEC.md` et ouvrez un ticket pour corriger le guide.

### Avant d'examiner

- Vous devez être un examinateur inscrit : votre nom et votre clé de signature doivent figurer dans [`MAINTAINERS.md`](https://github.com/cannux/.github/blob/main/MAINTAINERS.md). Seules les entrées d'examinateurs inscrits sont acceptées.
- Configurez une clé de signature et ajoutez-la à GitHub comme clé de signature, selon le [guide de contribution](https://github.com/cannux/.github/blob/main/CONTRIBUTING.md). Version abrégée pour la signature SSH :

  ```sh
  git config --global gpg.format ssh
  git config --global user.signingkey ~/.ssh/id_ed25519.pub
  git config --global commit.gpgsign true
  ```

- Lisez `SPEC.md`, la [politique de sécurité](https://github.com/cannux/.github/blob/main/SECURITY.md) et le [guide de contribution](https://github.com/cannux/.github/blob/main/CONTRIBUTING.md). Toute personne qui participe doit respecter le [code de conduite](https://github.com/cannux/.github/blob/main/CODE_OF_CONDUCT.md).
- L'examen commence par la base de confiance (niveau 0) : la chaîne de compilation, les bibliothèques de base, le gestionnaire de paquets, le noyau et le chargeur d'amorçage. Le niveau 1 (par exemple OpenSSH, OpenSSL, sudo, systemd, `ca-certificates`, NTP et DNS) vient ensuite.

### Quoi chercher

Il s'agit d'un audit de confiance, et non d'une révision de style. Ne consignez pas vos préférences de style comme des constatations. Vérifiez plutôt si le code fait ce qu'il prétend faire, et rien d'autre.

#### Provenance et intégrité

- Confirmez le paquet, la version et le chemin du fichier, et calculez vous-même l'empreinte (voir « Comment consigner une constatation » ci-dessous). Ne recopiez jamais une empreinte sans la vérifier sur les octets que vous avez examinés.
- Comparez le fichier à la source en amont de cette version exacte. Expliquez chaque différence : les correctifs, le code intégré et le code généré doivent avoir une raison visible.
- Une différence entre une archive publiée et la source en amont, sans explication, constitue une constatation.
- Repérez les objets binaires sans source correspondante, le code obscurci, et le code généré qui masque ce qui s'exécutera réellement.

#### Comportements inattendus

- Connexions réseau inattendues, adresses IP, noms d'hôte ou URL codés en dur, télémétrie, ou téléchargements au moment de la compilation ou de l'exécution.
- Scripts de compilation, d'installation et de maintenance qui font plus que leur tâche déclarée, qui exécutent des commandes inexpliquées, ou qui modifient le système en dehors du champ propre au paquet.
- Code qui communique avec des serveurs extérieurs, qui modifie des réglages de sécurité, ou qui introduit autrement un contrôle extérieur ou un comportement caché.

#### Code sensible sur le plan de la sécurité

- Analyse d'entrées non fiables, et endroits où une erreur pourrait permettre une injection de commandes, de chemins ou d'arguments, une corruption de la mémoire, ou une mauvaise vérification des longueurs et des limites.
- Vérifications d'authentification et d'autorisation, et frontières de privilèges : fichiers `setuid` ou `setgid`, règles sudo ou polkit, permissions de fichiers et fichiers temporaires.
- Cryptographie : algorithmes faibles ou improvisés, mauvais usage des bibliothèques cryptographiques, et génération peu sûre de clés ou d'aléatoire.
- Identifiants, jetons ou clés codés en dur, secrets écrits dans les journaux, et gestion des erreurs qui accorde l'accès en cas d'échec (fail open) au lieu de le refuser (fail closed).
- Tests ou vérifications de sécurité désactivés ou affaiblis, et options de compilation qui désactivent des protections.

Si vous ne pouvez pas vérifier quelque chose, dites-le dans les notes et laissez le verdict refléter l'incertitude. Une « préoccupation » honnête vaut mieux qu'une « conforme » que vous ne pouvez pas justifier. Ne recopiez jamais la valeur réelle d'un secret dans vos notes.

### Verdicts et portée

Chaque entrée porte un verdict et une portée, selon les valeurs définies dans `SPEC.md` :

| Verdict (`pass` / `concern` / `fail`) | Signification |
| --- | --- |
| `pass` (conforme) | Dans la portée déclarée, rien ne réduit la confiance dans ce fichier. Les limites de la portée vont dans les notes. |
| `concern` (préoccupation) | Une constatation, ou un élément invérifiable, que les utilisateurs ou les responsables devraient connaître. Dites quoi, et quelle est son importance. |
| `fail` (échec) | Ce fichier, en l'état, ne devrait pas inspirer confiance. Dites pourquoi, en langage clair. |

| Portée (`full` / `delta` / `automated`) | Signification |
| --- | --- |
| `full` (complète) | Le fichier au complet a été examiné. |
| `delta` (partielle) | Seules les modifications depuis une version ou une empreinte déjà examinée ont été examinées. |
| `automated` (automatisée) | Seuls des outils automatisés ont été exécutés; personne n'a lu le code à la main. Nommez les outils et leurs limites dans les notes. |

La portée doit correspondre au travail que vous avez réellement fait. Ne consignez jamais un examen `delta` ou `automated` comme un examen `full`, et ne signez jamais une entrée pour un travail que vous n'avez pas fait.

### Registre public ou signalement privé d'abord?

C'est la décision la plus importante d'un examen. Publier un détail peut fournir à un attaquant une recette utilisable.

**Signalez d'abord en privé, selon la politique de sécurité, si :**

- vous avez trouvé une vulnérabilité exploitable qui n'est pas encore connue du public ni corrigée;
- le problème touche des identifiants, des jetons, des clés ou d'autres secrets;
- vous soupçonnez une porte dérobée ou un comportement caché qui donne un contrôle extérieur;
- décrire le problème publiquement donnerait une preuve de concept, des étapes d'exploitation ou tout autre détail utile à un attaquant.

Dans ce cas : arrêtez-vous, et n'ouvrez ni ticket public, ni demande de tirage, ni validation, ni entrée au registre décrivant le problème. Signalez-le plutôt en privé (voir ci-dessous). Une fois la correction publiée, la constatation est consignée au registre public, comme le décrit la politique de sécurité.

**Consignez la constatation au registre public si :**

- il s'agit d'une préoccupation générale, d'une lacune de durcissement ou d'une faiblesse du code sans détail exploitable;
- le problème est déjà corrigé ou déjà divulgué publiquement;
- il s'agit d'un problème de provenance ou de transparence (par exemple une différence inexpliquée par rapport à la source en amont) sans détail exploitable.

Si vous n'êtes pas sûr du côté où se trouve une constatation, traitez-la d'abord comme privée et demandez aux responsables par le signalement privé.

#### Comment signaler en privé

Ne signalez pas de vulnérabilités au moyen de tickets, de discussions ou de demandes de tirage publics. Signalez-les en privé en suivant les étapes de signalement de la [politique de sécurité](https://github.com/cannux/.github/blob/main/SECURITY.md#signaler-une-vulnérabilité), qui est la seule source pour la façon de signaler (y compris le canal privé privilégié, les renseignements à inclure et le délai de divulgation) et pour les problèmes dans les logiciels Debian ou en amont. Suivez cette politique plutôt que tout résumé ici, afin que les étapes ne puissent pas diverger.

### Comment consigner une constatation

1. **Identifiez l'objet exact.** Notez le paquet, la version et le chemin du fichier. Calculez l'empreinte du fichier que vous avez examiné et conservez-la pour l'entrée :

   ```sh
   sha256sum path/to/file
   ```

   Recalculez l'empreinte chaque fois que vous revérifiez le fichier : l'entrée doit désigner les octets exacts que vous avez examinés.

2. **Décidez d'abord entre le public et le privé**, selon la section ci-dessus, avant d'écrire quoi que ce soit de public.

3. **Remplissez l'entrée** avec les champs définis dans `SPEC.md` : paquet, version, chemin du fichier, SHA-256, verdict, portée, examinateur, date, notes et signature. Ajoutez une nouvelle entrée pour chaque fichier et chaque version examinés. Ne modifiez pas les entrées signées par d'autres examinateurs, et ne réécrivez pas l'historique du registre.

4. **Rédigez les notes.** Dites ce que vous avez vérifié, à quoi vous avez comparé le fichier, et ce que vous avez trouvé, avec un emplacement qu'un deuxième examinateur peut retrouver (par exemple un nom de fonction ou un numéro de ligne dans cette version). Énoncez les répercussions en langage clair, et énoncez les limites : ce que la portée ne couvre pas, et ce que vous n'avez pas pu vérifier. Les notes publiques ne doivent contenir ni instructions d'exploitation ni valeur de secret.

5. **Choisissez le verdict et la portée** qui correspondent à vos preuves et au travail que vous avez réellement fait.

6. **Signez l'entrée, vérifiez-la et soumettez-la** selon la section suivante.

Une entrée, en squelette seulement (utilisez le format exact de `SPEC.md`; les indications entre crochets ci-dessous ne forment pas une entrée valide) :

```text
package: <nom du paquet>
version: <version du paquet>
file: <chemin du fichier>
sha256: <64 caractères hexadécimaux>
verdict: <pass, concern ou fail>
scope: <full, delta ou automated>
reviewer: <votre nom, tel qu'inscrit dans MAINTAINERS.md>
date: <AAAA-MM-JJ>
notes: <ce qui a été vérifié, ce qui a été trouvé, et les limites de l'examen>
signature: <votre signature sur cette entrée, selon SPEC.md>
```

### Comment signer une entrée au registre

- Ne signez que des entrées portant sur des examens que vous avez personnellement effectués, et seulement avec votre propre clé de signature inscrite. Ne signez jamais avec la clé d'une autre personne, et ne partagez jamais votre clé privée.
- Produisez la signature exactement comme `SPEC.md` le définit : signez les mêmes champs, sous la même forme, que ceux qu'un vérificateur contrôlera, et placez le résultat dans le champ `signature`. N'inventez pas votre propre sérialisation. Si la procédure de signature de `SPEC.md` n'est pas claire ou n'est pas encore disponible, demandez aux responsables avant de soumettre une entrée.
- Vérifiez l'entrée avant de la soumettre : recalculez le SHA-256 du fichier et confirmez qu'il correspond à l'entrée; confirmez que le verdict et la portée correspondent à vos notes; le nom et la date sont les vôtres; et la signature se vérifie avec la clé inscrite pour vous dans [`MAINTAINERS.md`](https://github.com/cannux/.github/blob/main/MAINTAINERS.md).
- La signature d'une validation est distincte de la signature de l'entrée, et les deux sont requises. Validez avec une validation signée et une attestation, comme l'exige le [guide de contribution](https://github.com/cannux/.github/blob/main/CONTRIBUTING.md) :

  ```sh
  git add <fichiers de l'entrée au registre>
  git commit -S -s -m "Consigner l'examen de <paquet> <version>: <verdict>"
  ```

- Ouvrez une demande de tirage vers `main` décrivant le paquet, la version, la portée et le verdict, et, pour les constatations privées, seulement qu'un signalement privé a été fait (sans détails). Les modifications au registre d'audit exigent toujours l'approbation d'un responsable avant la fusion; attendez donc l'examen d'un responsable.

#### Corriger une entrée

- **Avant la fusion :** corrigez l'entrée dans votre demande de tirage et signez-la de nouveau. Toute modification d'une entrée signée invalide l'ancienne signature.
- **Après la fusion :** ne modifiez pas une entrée signée en silence. Ouvrez une demande de tirage qui ajoute une entrée de correction et explique la correction, afin que l'historique reste vérifiable.
- **Quand le fichier change :** l'ancienne entrée cesse d'elle-même de s'appliquer, parce que son empreinte ne correspond plus. Le nouveau contenu exige un nouvel examen et une nouvelle entrée.

### Liste de vérification rapide

Avant de soumettre, confirmez que :

- [ ] l'empreinte de l'entrée est le SHA-256 du fichier exact indiqué dans l'entrée;
- [ ] le verdict et la portée correspondent au travail que vous avez réellement fait, et les notes énoncent les limites de l'examen;
- [ ] tout élément exploitable, secret ou non encore corrigé a d'abord été signalé en privé, sans rien à son sujet dans le public;
- [ ] les notes publiques ne contiennent ni instructions d'exploitation ni valeur de secret;
- [ ] l'entrée est signée avec votre propre clé inscrite, et la signature se vérifie;
- [ ] la validation est signée et porte une attestation, et un responsable a approuvé la demande de tirage.
