# SentiBOM

**SentiBOM, la sentinelle de vos SBOM.** *English below.*

SentiBOM aide les éditeurs de logiciels et d'applications (Gradle, Maven, Kotlin, Android, iOS, npm)
à préparer leurs obligations au titre du règlement européen sur la cyber-résilience (CRA), du poste du
développeur jusqu'au suivi de chaque version publiée.

Ce dépôt est l'**espace communautaire** de SentiBOM : présentation, retours, questions et notes de
version. Le code source du produit est privé et n'est pas publié ici.

## Ce que fait SentiBOM

- **SBOM** : un SBOM CycloneDX reproductible pour chaque projet (plugin Gradle, commande `sentibom`),
  avec les variantes Android et les cibles Kotlin Multiplatform.
- **Failles** : comparaison des composants aux bases publiques (OSV, catalogue KEV de la CISA), avec
  pour chaque faille la version qui la corrige.
- **Politique** : des règles qui font échouer un build ou déclenchent une alerte.
- **Mode local, sans compte** : l'analyse se fait sur votre poste ; seules les bases publiques de
  failles sont téléchargées.
- **Mode connecté** *(en préparation)* : chaque version publiée est suivie dans le temps, et une faille
  publiée après sa sortie déclenche une alerte sans nouvelle analyse.

SentiBOM aide à préparer ces obligations ; il ne garantit pas la conformité et ne remplace pas un
conseil juridique. Il ne dépose aucun signalement à votre place.

## Liens

- Documentation : https://docs.sentibom.com
- Site : https://sentibom.com

## Nous aider

- **Bug ou idée** : ouvrez une issue avec le modèle qui convient.
- **Faille de sécurité** : ne l'ouvrez **jamais** en issue publique ; écrivez à
  **security@sentibom.com** (voir [SECURITY.md](SECURITY.md)).
- **Contact** : contact@sentibom.com.

Merci de respecter le [code de conduite](CODE_OF_CONDUCT.md). Le support est décrit dans
[SUPPORT.md](SUPPORT.md).

---

# SentiBOM (English)

**SentiBOM, the sentinel for your SBOMs.**

SentiBOM helps software and app publishers (Gradle, Maven, Kotlin, Android, iOS, npm) prepare their
obligations under the EU Cyber Resilience Act (CRA), from the developer's machine to the follow-up of
every published release.

This repository is SentiBOM's **community space**: overview, feedback, questions and release notes.
The product source code is private and is not published here.

- **SBOMs**: a reproducible CycloneDX SBOM for each project (Gradle plugin, `sentibom` command), Android
  variants and Kotlin Multiplatform targets included.
- **Vulnerabilities**: components compared with public databases (OSV, CISA KEV catalog), with the
  fixing version for each vulnerability.
- **Policy**: rules that fail a build or raise an alert.
- **Local mode, no account**: analysis runs on your machine; only public vulnerability databases are
  downloaded.
- **Connected mode** *(coming)*: each published release is monitored over time, and a vulnerability
  published after its release raises an alert without a new analysis.

SentiBOM helps you prepare these obligations; it does not guarantee compliance, does not replace
legal advice and never files a report on your behalf.

- Bug or idea: open an issue with the matching template.
- Security vulnerability: **never** in a public issue; email **security@sentibom.com**.
- Contact: contact@sentibom.com.

---

© 2026 OdzalasApp Inc. Contenu de ce dépôt : tous droits réservés.
