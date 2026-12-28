# Planifier

> La gestion de projet agile dans la console de poad.io : éléments, epics, sprints, mêlée et suivi, avec un statut qui suit git.

*Démarrer un élément crée sa branche ; git fait avancer son statut.*

- À faire — l’élément attend
- En cours — branche feature/PA-42-…
- En revue — demande de fusion ouverte
- Fait — fusionné, définition cochée

**Planifier** range le travail d’un projet hébergé sur poad.io : des **éléments** (story, bug, tâche) regroupés en **epics**, planifiés en **sprints** ou en flux continu. Chaque élément a une clé courte (`PA-42`), un porteur et, une fois démarré, sa branche git. Le statut ne se déplace pas à la main : il suit git.

> Planifier n’existe que sur poad.io. Les données vivent avec les membres de l’organisation, pas dans le dépôt git du projet ; Exporter les rend en JSON ou en CSV.

## Où le trouver

| Écran | Ce qu’il montre |
| --- | --- |
| Planifier › Tableau agile | Les éléments du sprint par colonne (À faire, En cours, En revue, Fait), leurs alertes, le bouton Démarrer. |
| Planifier › Epics | Les epics, leur avancement et les sprints qu’ils couvrent ; un clic déplie leurs éléments. |
| Planifier › Backlog | Le sprint en cours, les suivants et le backlog ordonné ; la charge comparée à la vélocité. |
| Planifier › Mêlée | Le point quotidien de 15 minutes, prérempli depuis git, et les obstacles. |
| Planifier › Suivi | Burndown, vélocité, délai moyen, points d’attention, revue et rétro du sprint. |

## Démarrer un élément

**Démarrer** crée la branche `feature/<clé>-<titre>` depuis la branche principale (`bugfix/` pour un bug) et assigne l’élément à qui le démarre. Un Développeur démarre un élément qui n’est à personne ou qui lui est assigné.

- La case **Ouvrir un environnement éphémère** crée un environnement sur la branche. Il est facturé : la case n’est cochée d’office que si le réglage de Planifier le demande, et il faut le droit de créer des environnements (Mainteneur).
- Sur ton poste : `git fetch` puis `git switch feature/PA-42-…`, et tu travailles comme d’habitude.

## Le statut suit git

| Ce qui arrive dans git | Statut de l’élément |
| --- | --- |
| La branche est créée | En cours |
| Une demande de fusion est ouverte (Livraison › Git, Proposer) | En revue |
| La branche est fusionnée dans main et la définition de « fait » est cochée | Fait |
| Fusionnée, mais la définition n’est pas cochée | Reste En revue, avec un drapeau |

Seules la mise en pause et l’entrée ou la sortie d’un sprint se font à la main. Les sous-tâches sont de simples cases à cocher : elles n’ont pas de branche.

## Alertes

- En cours sans commit depuis 3 jours.
- En revue depuis plus de 24 h sans relecture.
- Ajouté en cours de sprint (le périmètre a bougé).
- Bloqué : un obstacle est signalé, avec son âge.
- Limite d’en-cours dépassée sur une colonne.

## Scrum ou Kanban

La méthode se choisit par projet, dans les réglages (menu **…** en haut de Planifier). En Scrum, un sprint a un objectif, des dates et une charge ; le clore reporte ce qui n’est pas fait. En Kanban, il n’y a pas de sprint : on suit les limites d’en-cours et le délai du démarrage à la fusion.

- **Estimation** en points (1, 2, 3, 5, 8), facultative : sans points, la vélocité compte des éléments.
- **Limites d’en-cours** pour En cours et En revue.
- **Définitions** de prêt et de fait, une ligne par condition.
- **Préfixe** des clés, tiré par défaut du nom du projet.

## Rôles

| Qui | Ce qu’il fait dans Planifier |
| --- | --- |
| Développeur | Crée et démarre des éléments, coche les sous-tâches, signale un obstacle, dit son point de mêlée. |
| Product Owner | Ordonne le backlog et prépare les sprints. Sans Product Owner nommé, les Développeurs ordonnent. |
| Scrum Master | Démarre et clôt les sprints, suit et lève les obstacles. |
| Lecture | Voit tout, sans rien changer. |

Product Owner et Scrum Master sont des casquettes données dans la vue Membres (dans les Réglages) : elles n’ouvrent aucun droit technique sur le projet.

## Pro et Équipe

|  | Pro | Équipe |
| --- | --- | --- |
| Tableau | 3 colonnes (À faire, En cours, Fait) | 4 colonnes, avec En revue |
| Regroupement | Objectifs | Epics |
| Sprints, points, mêlée, suivi | Non | Oui |
| Rôles Product Owner et Scrum Master | Non | Oui |

## Assistants et journaux

Le serveur MCP du projet lit Planifier (`planning_read` : tableau, élément, mêlée, suivi), crée un élément (`planning_item_create`) et le démarre (`planning_item_start`). Chaque geste laisse une ligne `planning_*` au puits, avec la clé de l’élément :

```bash
poad logs planning item=PA-42
```
