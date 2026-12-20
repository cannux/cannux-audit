<p align="center">
  <a href="https://cannux.ca/">
    <img src="https://cannux.ca/images/Tuque.svg" alt="Tuque, the Cannux mascot" width="96">
  </a>
</p>

<h1 align="center">cannux-audit</h1>

<p align="center">
  The signed public ledger of code reviews: which files were reviewed, by whom, and what was found.<br>
  <a href="https://cannux.ca/">cannux.ca</a> ·
  <a href="https://github.com/cannux/cannux">Main repository</a> ·
  <a href="https://cannux.ca/fr/">Français</a>
</p>

> **Status: ready for the first reviews.** The ledger format ([SPEC.md](SPEC.md)), the [reviewer guide](REVIEWER-GUIDE.md) and the check that verifies every signed entry are in place. No reviews have been recorded yet.

## What it is

The heart of Cannux: a public record of every code review. Each entry records a file's SHA-256 hash, the package and version, the verdict (pass, concern or fail), the scope of the review, the reviewer and the date, and is signed by the reviewer.

Reviews are tied to file contents, not file names. If upstream changes a file, its hash changes and it goes back to unreviewed automatically.

## Using it

The ledger format is defined in [`SPEC.md`](SPEC.md), and the [cannux-ledger](https://github.com/cannux/cannux-ledger) tool writes and verifies entries. Reviewers follow the [reviewer guide](REVIEWER-GUIDE.md): what to look for, how to record a finding, how to sign a ledger entry, and when a finding must go through the security policy instead. Review starts with the trust root: the compiler toolchain, core libraries, package manager, kernel and bootloader. **Found a security vulnerability?** Report it privately through the [Cannux security policy](https://github.com/cannux/.github/blob/main/SECURITY.md) first. It is added to the public ledger once a fix ships.

## Contributing

Contributions are welcome. Please read the [contributing guide](https://github.com/cannux/.github/blob/main/CONTRIBUTING.md) and the [security policy](https://github.com/cannux/.github/blob/main/SECURITY.md) and follow the [code of conduct](https://github.com/cannux/.github/blob/main/CODE_OF_CONDUCT.md). All commits must be signed.

## Licence

[Creative Commons Attribution 4.0 International](LICENCE) (CC BY 4.0)

---

<details>
<summary><strong>Français</strong></summary>

<br>

**cannux-audit** : Le registre public et signé des examens de code : quels fichiers ont été examinés, par qui, et ce qui a été trouvé.

> **État : prêt pour les premiers examens.** Le format du registre ([SPEC.md](SPEC.md)), le [guide de l'examinateur](REVIEWER-GUIDE.md) et la vérification de chaque entrée signée sont en place. Aucun examen n'a encore été consigné.

#### Description

Le cœur de Cannux : un registre public de chaque examen de code. Chaque entrée consigne l'empreinte SHA-256 d'un fichier, le paquet et la version, le verdict (conforme, préoccupation ou échec), la portée de l'examen, l'examinateur et la date, et est signée par l'examinateur.

Les examens sont liés au contenu des fichiers, non à leur nom. Si un fichier change en amont, son empreinte change et il redevient automatiquement non examiné.

#### Utilisation

Le format du registre est défini dans [`SPEC.md`](SPEC.md), et l'outil [cannux-ledger](https://github.com/cannux/cannux-ledger) rédige et vérifie les entrées. Les examinateurs suivent le [guide de l'examinateur](REVIEWER-GUIDE.md) : quoi chercher, comment consigner une constatation, comment signer une entrée au registre, et dans quels cas une constatation doit passer par la politique de sécurité plutôt que par le registre. L'examen commence par la base de confiance : la chaîne de compilation, les bibliothèques de base, le gestionnaire de paquets, le noyau et le chargeur d'amorçage. **Vous avez trouvé une vulnérabilité?** Signalez-la d'abord en privé selon la [politique de sécurité de Cannux](https://github.com/cannux/.github/blob/main/SECURITY.md). Elle est ajoutée au registre public une fois corrigée.

#### Contribuer

Les contributions sont les bienvenues. Veuillez lire le [guide de contribution](https://github.com/cannux/.github/blob/main/CONTRIBUTING.md) et la [politique de sécurité](https://github.com/cannux/.github/blob/main/SECURITY.md) et respecter le [code de conduite](https://github.com/cannux/.github/blob/main/CODE_OF_CONDUCT.md). Toutes les validations (commits) doivent être signées.

#### Licence

[Creative Commons Attribution 4.0 International](LICENCE) (CC BY 4.0)

</details>

<p align="center"><sub>Part of <a href="https://cannux.ca/">Cannux</a>, a community-run sovereign Canadian Linux distribution · Not affiliated with the Government of Canada</sub></p>
