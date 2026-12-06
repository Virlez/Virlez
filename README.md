🇫🇷 **Français** · 🇬🇧 [English](https://github.com/Virlez/Virlez/blob/main/README.en.md)

# Bienvenue sur mon GitHub !

**Quality Engineering · Logiciels libres et projets communautaires · Développement agentique**

Je suis ingénieur QA Automation, passionné par la qualité logicielle et les outils qui facilitent le quotidien. En dehors de mon travail, je conçois et maintiens des produits pour les communautés dont je fais partie : jeu de rôle, accessibilité numérique ou encore apprentissage.

La plupart naissent d'un besoin concret, rencontré par d'autres utilisateurs ou par moi-même. J'aime les faire évoluer avec les personnes qui s'en servent, recueillir leurs retours et leur proposer des outils utiles, fiables et accessibles.

## Mes projets

### 🎲 [Rollz](https://github.com/Virlez/rollz)

**Lanceur de dés pour les jeux de rôle sur table — Web, PWA et bot Discord.**

Formules avancées, favoris, historique et tirages via RANDOM.ORG, avec un repli sur Web Crypto lorsque le service est indisponible. Le projet est sous licence GPL v3.

[Utiliser Rollz](https://virlez.github.io/rollz/) · [Guide utilisateur](https://github.com/Virlez/rollz/blob/main/docs/WIKI_UTILISATEUR.md) · [Dépôt](https://github.com/Virlez/rollz)

<details>
<summary>À propos de la qualité technique</summary>

- JavaScript, TypeScript, Vitest et Playwright ; tests unitaires, d'intégration et E2E.
- Contrôle du hasard dans les tests, simulation des erreurs réseau et vérification du mécanisme de repli.
- Rééquilibrage de la pyramide : 157 tests unitaires et 122 scénarios E2E par navigateur lors de la campagne documentée, sans perte du score de mutation mesuré.
- Score Stryker passé de 17,41 % à 93,96 % sur 1 522 mutations de huit fichiers métier (dont sept timeouts comptabilisés). Seuil CI de 90 % ; ce score ne couvre pas toute l'application.
- Vérification Chromium sur les PR, puis Chromium, Firefox et WebKit sur `main`.

[Stratégie de test et résultats](https://github.com/Virlez/rollz/blob/main/docs/MUTATION_TESTING.md)

</details>

### 🛡️ [Compagnon D&D 5.5 FR](https://github.com/Virlez/compagnon-dd55-fr)

**Extension Chrome/Edge pour les joueurs francophones de D&D 2024 sur Roll20.**

Née des difficultés rencontrées par les joueurs de mon groupe avec les fiches et les règles en anglais, elle traduit l'interface et donne accès à un compendium et à un bestiaire intégrés à la table.

[Installer l'extension](https://chromewebstore.google.com/detail/compagnon-dd-55-fr/hamfahkbjnljnmcofgefoimhaabmjalb) · [Dépôt](https://github.com/Virlez/compagnon-dd55-fr)

<details>
<summary>À propos de la qualité technique</summary>

- TypeScript, Vitest, Playwright et validation du véritable package d'extension dans Chromium.
- Mutation testing sur quatre modules critiques (sauvegardes, collections, premier démarrage et URL externes) : 51,38 % à 97,66 %, soit 460 mutations détectées sur 471 lors de la mesure du 29 octobre 2026.
- Seuil de mutation de 90 % en CI, audit des dépendances, tests de régression de sécurité et checklist de publication.

[Mutation testing](https://github.com/Virlez/compagnon-dd55-fr/blob/main/docs/MUTATION-TESTING.md) · [Revue de sécurité](https://github.com/Virlez/compagnon-dd55-fr/blob/main/docs/SECURITY-REVIEW-1.4.2.md)

</details>

### 📚 Réviz — ISTQB CT-AI

**Application de révision en français, sur Android et sur le Web.**

Créée en quelques jours pendant ma formation pour préparer la certification ISTQB CT-AI v2.0, puis adaptée au Web à la demande d'autres stagiaires qui ne disposaient pas d'Android. Elle propose 270 questions couvrant les 43 objectifs d'apprentissage examinables, des fiches, des examens blancs et un suivi de progression. C'est un support indépendant de l'ISTQB.

[Réviser sur le Web](https://virlez.github.io/Reviz-ISTQB-IA-web/) · [Télécharger l'APK Android](https://github.com/Virlez/Reviz-ISTQB-IA/releases) · [Sources Android](https://github.com/Virlez/Reviz-ISTQB-IA) · [Sources Web](https://github.com/Virlez/Reviz-ISTQB-IA-web)

<details>
<summary>À propos de la qualité technique</summary>

- Développement avec Codex Cloud et des skills, piloté par une vision produit, une architecture et une stratégie de validation, avec des revues pendant mes pauses de formation.
- Tests intégrés dès le développement, puis renforcés à plusieurs niveaux avant la migration vers Kotlin et Jetpack Compose : règles métier, intégration SQLite, conservation des sessions et de l'historique, parcours instrumentés Android. Migration sans régression constatée.
- La confiance acquise dans ces tests m'a ensuite permis d'aborder sereinement le portage Web et d'adapter les scénarios à Playwright.
- 12 mutations ciblées détectées sur Android et 10 sur le Web lors des vérifications consultées ; il ne s'agit pas de scores globaux de mutation.
- Contrôles responsive, texte à 200 %, navigation clavier et axe dans les deux thèmes ; publication Web conditionnée par la réussite des vérifications. Ces contrôles ne constituent pas un audit RGAA complet.

[Stratégie Android](https://github.com/Virlez/Reviz-ISTQB-IA/blob/main/tests/README.md) · [Vérifications Web](https://github.com/Virlez/Reviz-ISTQB-IA-web#vérification)

</details>

### 🔗 [Dot to Discord](https://github.com/Virlez/dot-to-discord)

**Passerelle auto-hébergée entre Discord et les assistants personnels ChatGPT Dots.**

Dot to Discord est la version publique et réutilisable d'un système que j'ai conçu pour mon projet communautaire Fallout Gate. J'ai souhaité partager cette expérimentation dans un esprit open source, afin que d'autres puissent s'en inspirer, l'adapter à leurs besoins et explorer les usages des assistants agentiques dans leurs propres communautés.

La passerelle utilise une file de tâches GitHub privée pour transmettre les demandes depuis Discord et consulter les réponses validées. Elle prend en charge plusieurs serveurs Discord et propose, en option, des notifications, des signaux de réveil et deux serveurs MCP indépendants. C'est un projet communautaire, non officiel.

[Guide d'installation](https://github.com/Virlez/dot-to-discord/blob/main/docs/quickstart.md) · [Dépôt](https://github.com/Virlez/dot-to-discord)

<details>
<summary>À propos de la qualité technique</summary>

- Python, SQLite, API GitHub et Discord, Docker Compose et MCP (stdio).
- Séparation de la lecture des tâches et de la publication Discord dans deux serveurs MCP aux permissions et destinations restreintes.
- Webhooks signés HMAC, vérification des identités et des autorisations, isolation des routes par serveur et canal, et traitement des demandes comme des entrées non fiables.
- Outbox persistante et réconciliation avec GitHub après interruption ; gestion des écritures ambiguës sans réémission automatique susceptible de créer des doublons.
- Tests avec mocks des API, tests de concurrence, de récupération et de redémarrage de processus, ainsi que contrôles des restrictions d'accès MCP.
- Le réveil automatique dépend des événements pris en charge par le Dot ; la file manuelle reste utilisable. Les tests simulés ne remplacent pas la validation des intégrations et de l'hébergement réels.

[Résilience et récupération](https://github.com/Virlez/dot-to-discord/blob/main/docs/wake.md) · [MCP de lecture](https://github.com/Virlez/dot-to-discord/blob/main/docs/mcp-tasks.md) · [MCP de publication](https://github.com/Virlez/dot-to-discord/blob/main/docs/mcp-discord.md) · [Tests](https://github.com/Virlez/dot-to-discord/tree/main/tests)

</details>

### 🌌 [Nexus RP](https://github.com/Virlez/swtor-rp-companion)

**Compagnon de jeu de rôle pour Star Wars: The Old Republic — alpha Windows.**

Overlay, carnets privés, personnages, notes d'événements et OCR à la demande. L'alpha fonctionne en local, sans serveur ni compte Discord. Mon objectif est de stabiliser les usages locaux avec les joueurs avant d'introduire progressivement les fonctionnalités communautaires.

[Essayer l'alpha](https://github.com/Virlez/swtor-rp-companion/releases) · [Guide de démarrage](https://github.com/Virlez/swtor-rp-companion/blob/main/docs/ALPHA.md) · [Dépôt](https://github.com/Virlez/swtor-rp-companion)

<details>
<summary>À propos de la qualité technique</summary>

- Rust, egui, SQLite, OCR Windows ; séparation des profils locaux, démo et communautaires.
- Tests automatisés des règles métier, de la persistance, de l'API et de certaines transitions natives Windows. Un test du rendu OpenGL a été vérifié en retirant temporairement le correctif pour s'assurer qu'il détectait la régression.
- Mes propres tests manuels et exploratoires en jeu complètent ces vérifications. Les alpha testeurs élargissent la couverture aux résolutions, au DPI, aux configurations et aux interfaces SWTOR personnalisées.
- Je guide les testeurs sur les informations à transmettre en cas de bug pour faciliter la reproduction. Leurs retours servent aussi à vérifier l'intérêt des nouvelles fonctionnalités et à prioriser les prochaines itérations.
- 40 tests réussis dans le rapport du 1er décembre 2026 ; la validation en jeu reste indispensable.

[Architecture](https://github.com/Virlez/swtor-rp-companion/blob/main/docs/ARCHITECTURE.md) · [Protocole de validation](https://github.com/Virlez/swtor-rp-companion/blob/main/docs/VALIDATION.md) · [Historique des vérifications](https://github.com/Virlez/swtor-rp-companion/blob/main/docs/BUILD-REPORT.md)

</details>

### 📖 [Liro](https://github.com/Virlez/liro)

**Extension d'aide à la lecture, locale et sans compte.**

Liro répond notamment à un besoin peu couvert par les outils de lecture : rendre accessible le texte non sélectionnable d'une image ou d'une page numérisée. L'OCR local, les aides visuelles, la synthèse vocale et les réglages de lecture permettent d'adapter l'expérience à ses préférences. Le projet est en validation auprès de premiers testeurs.

[Installer Liro sur le Chrome Web Store](https://chromewebstore.google.com/detail/mjgilopphaeckncbichijinmhkpfjonc) · [Dépôt et documentation](https://github.com/Virlez/liro)

<details>
<summary>À propos de la qualité technique</summary>

- React, TypeScript, Tesseract et WebAssembly ; traitement local et permissions navigateur limitées.
- Tests Vitest des règles de segmentation, de progression, des réglages et de l'assainissement du contenu ; scénarios Playwright avec des pages de test locales.
- Vérification du clavier, du focus, des thèmes, du zoom à 200 % et de la réduction des mouvements.
- Les essais avec lecteurs d'écran, la compatibilité Firefox et la diversité des contenus OCR restent des axes de validation.

[Architecture et tests](https://github.com/Virlez/liro#architecture) · [Confidentialité](https://github.com/Virlez/liro/blob/main/PRIVACY.md)

</details>

### 🧩 [Rusty VTT](https://github.com/Virlez/rusty-vtt)

**Prototype de table virtuelle indépendante, légère et en français.**

Une expérimentation autour d'une table de jeu de rôle multijoueur avec serveur Rust, sans service hébergé obligatoire. Elle me permet notamment d'explorer les enjeux de confidentialité, de persistance et de synchronisation entre joueurs.

[Découvrir le prototype](https://github.com/Virlez/rusty-vtt)

<details>
<summary>À propos de la qualité technique</summary>

- Backend Rust (Axum/Tokio), frontend Web ; développement largement assisté par des agents IA, avec pilotage de l'architecture et de la validation de ma part.
- Tests unitaires, neuf propriétés génératives avec `proptest`, sept suites d'intégration HTTP sur le véritable serveur et onze scénarios Playwright sur trois moteurs (33 exécutions).
- Vérification des autorisations, des données privées, des pannes réelles d'écriture, de la concurrence et de la reconnexion SSE après interruption.
- Mutation testing du noyau critique avec `cargo-mutants` à déclenchement manuel, sans score global annoncé.

[Stratégie, couverture et limites](https://github.com/Virlez/rusty-vtt/blob/main/docs/TESTING.md)

</details>

## Ma façon de travailler

Mon métier est le Quality Engineering : je conçois des stratégies de test, des architectures d'automatisation et j'accompagne les équipes de développement. Je transpose ces pratiques à mes propres produits, qu'ils soient écrits en TypeScript, Rust, Kotlin ou dans une autre technologie.

- **Partir du besoin.** Échanger avec les utilisateurs, livrer par incréments et ajuster les priorités aux usages réels.
- **Concevoir pour pouvoir vérifier.** Définir l'architecture et les comportements attendus, identifier les risques et choisir les niveaux de test adaptés.
- **Privilégier des tests efficaces.** Utiliser le mutation testing lorsque c'est pertinent, vérifier les cas limites, la résilience et les comportements négatifs, plutôt que multiplier les tests sans objectif.
- **Automatiser ce qui mérite de l'être.** Combiner CI/CD, tests automatisés, tests manuels et exploratoires, en fonction du produit et de ses contraintes.
- **Faire évoluer le produit avec confiance.** Conserver les données utilisateurs, documenter les limites et capitaliser sur les retours et les régressions.

J'utilise des agents IA pour accélérer une partie du développement. Je reste responsable de la vision, des choix d'architecture, de la stratégie de validation, des revues et des décisions de livraison. Les tests et l'intégration continue constituent une partie essentielle des garde-fous de cette démarche, même sans dispositif d'orchestration complexe.

## Côté professionnel

Je travaille dans la QA Automation et le Quality Engineering, avec une attention particulière à l'architecture de tests, la non-régression, la qualité des fonctionnalités intégrant de l'IA et l'accompagnement des développeurs.

**Quelques outils et pratiques :** Playwright, TypeScript, C#/.NET, REST, SQL, Vitest, Stryker, GitHub Actions, Azure Pipelines, tests basés sur les risques, mutation testing, property-based testing et Quality Assistance.

**Certifications ISTQB :** Foundation Level, Test Automation Engineer (CT-TAE), AI Testing (CT-AI v2.0).

## Retours et contributions

Si tu utilises l'un de ces outils, tes retours sont les bienvenus, qu'il s'agisse d'un bug, d'un besoin ou d'une suggestion d'amélioration. Les issues des dépôts sont un bon point de départ. Pour un bug, indique si possible la version, ton environnement, les étapes de reproduction et ce que tu attendais, sans partager de données privées.

Les sources et les stratégies de validation sont publiques. Plusieurs produits sont sous licence libre ; consulte la licence propre à chaque dépôt avant toute réutilisation ou redistribution.
