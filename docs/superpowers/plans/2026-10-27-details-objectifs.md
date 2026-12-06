# Fiche détaillée des objectifs — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Ouvrir chaque objectif pour y écrire des notes et ranger des liens vers des vidéos ou d’autres ressources.

**Architecture:** Étendre les objectifs existants avec un champ facultatif `details`, puis ajouter une fiche latérale sur le modèle du tiroir de séances. Utiliser les chemins actuels de validation, sauvegarde locale, export/import et synchronisation privée. Aucun nouveau service ni changement de base de données.

**Tech Stack:** HTML/CSS/JavaScript existants, Node `node:test`, contrôleur de comptes actuel.

**Spec:** [Conception proposée](../specs/2026-10-27-details-objectifs-design.md).

**Statut :** plan préparé, non exécuté. Les choix de limites et de présentation sont proposés dans la conception jointe.

## Global Constraints

- Ancien objectif sans `details` : équivalent à des notes vides et zéro ressource ; il reste valide.
- Notes : texte simple, sauts de ligne conservés, 20 000 caractères maximum.
- Ressources : 50 maximum par objectif ; titre de 1 à 160 caractères ; URL de 1 à 2 048 caractères ; identifiants uniques et stables.
- Seules les adresses absolues HTTP et HTTPS sont acceptées ; identifiants/mots de passe incorporés dans une URL refusés. Pas de HTML exécuté dans les notes ou les titres.
- Les liens s’ouvrent dans un nouvel onglet avec `noopener noreferrer`.
- Aucune publication des notes : elles restent dans l’espace local ou dans le compte privé existant.
- Conserver les îlots compacts, les dates, les séances, les habitudes et les bilans existants.
- Réutiliser les styles Doux et Coloré et les fenêtres de l’application ; éviter les confirmations natives du navigateur qui ont déjà bloqué la vérification.

## Review Focus

- Import ancien ou détail partiellement invalide : conserver la compatibilité sans accepter de contenu corrompu — tâche 1.
- Adresse `javascript:`, HTML et URL avec identifiants : refuser le lien dangereux et afficher le texte littéralement — tâches 1 et 2.
- Brouillon non enregistré lors d’une fermeture ou d’un changement d’objectif : proposer un choix explicite et ne pas le perdre silencieusement — tâche 2.
- Changement de compte, accès verrouillé ou sauvegarde en conflit : ne jamais afficher ou écrire les détails sous la mauvaise identité — tâche 3.
- Petits écrans et navigation au clavier : tous les champs et les boutons restent accessibles sans agrandir les îlots — tâches 2 et 3.

## Fichiers concernés

- `index.html` : helpers Core, validation d’import, ouverture/rendu de fiche, brouillon et événements, styles, nettoyage lors des transitions de compte.
- `tests/details-objectifs.test.cjs` (nouveau) : données, limites et URL.
- `tests/interactions.test.cjs` : parcours réels d’ouverture et d’édition via le harnais existant.
- `tests/comptes-ui.test.cjs` : transitions d’identité et fermeture des brouillons.
- `tests/comptes-sync.test.cjs` : conservation des détails dans les documents synchronisés.
- `README.md` : explication courte de la fiche et de sa sauvegarde, en préservant les modifications locales déjà présentes.

### Task 1: Données, validation et compatibilité

**Interfaces :**
- `Core.goalDetails(goal) -> {notes, resources}` : renvoyer une copie vide si le champ est absent, sans modifier l’objectif.
- `Core.setGoalDetails(state, goalId, details) -> void` : valider la totalité du contenu, puis remplacer seulement `goal.details` ; refuser un objectif introuvable ou un contenu invalide sans mutation partielle.
- Étendre `Core.validateShape` pour vérifier `details` seulement quand il est présent, sans changer le numéro de format 2.

- [ ] Écrire les tests des helpers : objectif ancien, notes multilignes, ressource valide, refus de 20 001 caractères, 51 ressources, identifiants doublons, titre vide, URL relative, `javascript:`, `data:` et URL contenant un mot de passe. Vérifier l’absence de mutation après refus.
- [ ] Exécuter `node --test tests/details-objectifs.test.cjs` et constater l’échec lié aux helpers manquants.
- [ ] Implémenter les deux helpers dans le bloc Core existant et les exposer dans son objet de retour. Parser les URL avec `URL`, limiter les protocoles, vérifier les types avant toute normalisation ; conserver les notes telles quelles.
- [ ] Ajouter et faire passer les tests export/import : aller-retour avec notes et liens inchangés, ancienne sauvegarde acceptée, import invalide rejeté sans remplacement des données actuelles. Les contextes VM du nouveau test doivent fournir `URL`.
- [ ] Exécuter `TZ=America/Toronto npm test` ; tous les tests doivent passer.
- [ ] Créer un commit limité aux données et à leurs tests.

### Task 2: Fiche, notes et ressources

**Interfaces :**
- `openGoalDetails(goalId, opener)` : ouvrir la fiche et initialiser un brouillon indépendant à partir de `Core.goalDetails`.
- `renderGoalDetails()` : rendre le brouillon et les informations de l’objectif avec `Core.escapeHTML`.
- `saveGoalDetails() -> boolean` : refuser un brouillon invalide ou un compte verrouillé ; sinon appeler `Core.setGoalDetails`, puis le chemin `commit` actuel. Une réussite signifie enregistré localement ou remis au contrôleur de synchronisation ; elle ne garantit pas l’arrivée au serveur en cas de réseau indisponible.
- `requestCloseGoalDetails(nextGoalId = null)` : fermer directement si rien n’a changé ; sinon ouvrir le choix Enregistrer/Abandonner/Continuer à écrire. N’abandonner le brouillon après Enregistrer que si sa sauvegarde est acceptée.

- [ ] Écrire un test d’interaction qui ouvre la fiche depuis le titre, écrit deux lignes et un lien, enregistre, puis rouvre et retrouve exactement ces valeurs. Vérifier que le crayon continue d’ouvrir les réglages.
- [ ] Constater l’échec du test sur l’absence du parcours.
- [ ] Ajouter une région latérale dédiée, fermable, et un bouton « Détails » dans l’îlot ; rendre le titre cliquable. Reprendre les styles et les dimensions du tiroir de séances, sans afficher la description complète dans l’îlot.
- [ ] Ajouter le champ « Description et notes » et les lignes de ressources avec titre, adresse et actions Ajouter/Ouvrir/Retirer. Garder le brouillon en mémoire pendant la saisie ; ne pas recréer les champs à chaque frappe.
- [ ] Brancher Enregistrer, l’indication de brouillon et la fermeture explicite. Fermer le tiroir de séances à l’ouverture de la fiche ; ouvrir les séances depuis la fiche après avoir traité tout brouillon.
- [ ] Ajouter les tests : ouverture alternée de deux objectifs, modification/retrait d’un lien, annulation d’une fermeture, abandon explicite, échec de validation laissant la saisie intacte. Vérifier que notes et liens n’altèrent ni dates ni pourcentage des séances.
- [ ] Ajouter les tests de rendu pour `<script>` et titres contenant des guillemets : aucun HTML exécutable et attributs de liens correctement échappés, avec `target="_blank"` et `rel="noopener noreferrer"`.
- [ ] Exécuter `TZ=America/Toronto npm test` ; tous les tests doivent passer.
- [ ] Créer un commit de la fiche et de ses interactions.

### Task 3: Sauvegarde privée, accessibilité et livraison

**Interfaces :** réutiliser le contrôleur de comptes actuel et sa notion de génération/identité ; compléter le nettoyage UI déjà effectué par `window.RythmeApp.applyAccountSnapshot`.

- [ ] Écrire les tests de synchronisation d’un document contenant `goal.details` : aller-retour préservant notes et ressources, passage hors ligne conservant la copie locale.
- [ ] Écrire les tests UI : déconnexion/changement d’identité ferme et efface le brouillon visible ; un enregistrement retardé ne peut pas modifier le compte suivant ; le verrouillage ou conflit interdit l’enregistrement tout en permettant une fermeture sûre.
- [ ] Constater les échecs attendus sur les protections de la nouvelle fiche, puis implémenter son nettoyage et sa garde d’identité. Ne pas modifier les politiques RLS ou introduire une nouvelle table.
- [ ] Ajouter les labels et une action de fermeture accessibles au clavier. Gérer Échap avec le même traitement des modifications non enregistrées, puis restituer le focus au contrôle d’ouverture encore présent.
- [ ] Vérifier visuellement le tiroir sur écran large et à 390 px : champs accessibles, textes longs repliés, actions visibles, modes Doux et Coloré lisibles. Utiliser uniquement les moyens de navigateur autorisés ; ne pas contourner la restriction déjà rencontrée sur l’ouverture du fichier local.
- [ ] Exécuter `TZ=America/Toronto npm test` et `git diff --check`, puis revoir le diff complet des seuls fichiers de cette fonctionnalité.
- [ ] Mettre à jour le mode d’emploi dans `README.md`, en conservant les autres modifications locales, et créer le commit final.
- [ ] Lors de l’exécution, publier sur l’adresse GitHub Pages existante uniquement dans le périmètre autorisé, préserver tous les fichiers distants et vérifier le déploiement terminé. Tester l’ouverture d’une fiche et un lien sur le site HTTPS ; conserver un aperçu et retirer les données de test sans toucher aux objectifs réels.

## Contrôle de couverture du plan

- Ouvrir un objectif : tâche 2.
- Écrire et retrouver ses détails : tâches 1 et 2.
- Ajouter et gérer des liens vidéo/autres ressources : tâches 1 et 2.
- Conservation locale, export/import et compte : tâches 1 et 3.
- Ne pas gonfler les îlots ou modifier la progression : tâche 2.
- Les cinq conditions de Review Focus ont chacune une vérification dans les tâches indiquées.
