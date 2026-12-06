# Fiche détaillée d’un objectif

Statut : proposition de conception pour la planification demandée le 27 octobre 2026. Aucun changement fonctionnel ni déploiement dans cette étape.

## Intention

Permettre d’approfondir chaque objectif : ouvrir ses détails, écrire des explications et conserver des liens vers des vidéos et d’autres ressources. Les informations restent attachées à cet objectif, dans le même espace privé que ses séances.

## Approches

- **Fiche latérale dédiée — proposition retenue pour ce plan.** Accessible depuis le titre ou un bouton « Détails ». Elle conserve le calendrier et la liste à portée de main, selon le modèle du tiroir de séances existant.
- **Tout ajouter au formulaire Modifier.** Moins de nouveaux éléments, mais le formulaire est déjà long et mélange les réglages de dates avec le contenu de travail.
- **Page complète par objectif.** Plus d’espace pour de gros dossiers, mais éloigne du calendrier et demande une navigation supplémentaire.

Le choix de la fiche latérale est une proposition de l’agent, pas une préférence explicitement exprimée par l’utilisateur.

## Expérience prévue

1. Cliquer sur le titre d’un objectif ou sur « Détails » ouvre sa fiche. Le crayon conserve son rôle de modification des réglages.
2. La fiche montre le nom, le groupe et la progression des séances, puis deux parties éditables : « Description et notes » et « Ressources ».
3. Chaque ressource possède un titre et une adresse. Exemple : « Vidéo — les bases du japonais » et son lien YouTube. Ajouter, modifier, ouvrir et retirer un lien sont possibles.
4. Un bouton « Enregistrer » sauvegarde les notes et les ressources ensemble. L’état « Modifications non enregistrées » reste visible pendant l’édition.
5. La fermeture ou l’ouverture d’un autre objectif avec un brouillon propose « Enregistrer », « Abandonner » et « Continuer à écrire », via une fenêtre de l’application. Une déconnexion ferme la fiche et retire le brouillon de l’affichage ; il n’est jamais transféré vers un autre compte.
6. Sur téléphone, la fiche occupe la largeur disponible avec un défilement vertical. Son bouton Fermer reste accessible. Au clavier, le focus entre dans la fiche puis revient au bouton d’ouverture.

## Données et limites proposées

Ajouter à chaque objectif un champ facultatif :

```json
{"details":{"notes":"","resources":[{"id":"identifiant-stable","title":"Cours débutant","url":"https://exemple.org/cours"}]}}
```

- Ancien objectif sans `details` : équivalent à des notes vides et zéro ressource ; il reste valide.
- Notes : texte simple, sauts de ligne conservés, 20 000 caractères maximum.
- Ressources : 50 maximum par objectif ; titre de 1 à 160 caractères ; URL de 1 à 2 048 caractères ; identifiants uniques et stables.
- Seules les adresses absolues HTTP et HTTPS sont acceptées ; identifiants/mots de passe incorporés dans une URL refusés. Pas de HTML exécuté dans les notes ou les titres.
- Les liens s’ouvrent dans un nouvel onglet avec `noopener noreferrer`.
- Les détails suivent l’export/import JSON et la synchronisation du compte existants. Aucune nouvelle table ni permission Supabase n’est nécessaire : le document de travail est déjà stocké en JSON.
- L’ancienne sauvegarde, les dates, les séances et le bilan final restent conservés.

## Hors périmètre

Pas d’hébergement de fichiers, d’intégration vidéo automatique, d’analyse du contenu des liens, de partage public des notes, de nouveaux comptes, ni de sous-objectifs ou de tâches supplémentaires. La progression continue de dépendre des séances effectuées ; les ressources ne la modifient pas.

## Critères de réussite

Une personne peut ouvrir deux objectifs à tour de rôle, retrouver leurs notes et ressources distinctes après rechargement ou import, et utiliser les liens sans modifier les séances. Les textes malveillants restent du texte. Une transition de compte ne révèle jamais le brouillon d’un autre utilisateur.
