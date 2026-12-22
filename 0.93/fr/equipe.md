# Équipe

> Travailler à plusieurs : rôles dans l’organisation, rôle par projet, invitations, retrait, transfert, équipes, branches protégées, Intégrateurs et Responsables des mises en ligne.

Une organisation **Équipe** réunit plusieurs personnes. Les droits ont **deux étages** : chacune a un rôle dans l’organisation et, si elle est Membre, un rôle sur chaque projet qu’on lui ouvre. Elle ne voit rien d’autre : pas même le nom des autres projets.

> L’offre Pro est faite pour une personne. Les invitations n’existent que dans une organisation Équipe. Ton espace personnel ne se partage pas.

## Rôles dans l’organisation

| Rôle | Ce qu’il permet |
| --- | --- |
| Propriétaire | Tout, y compris la facturation et les autres Propriétaires. Il y en a toujours au moins un. Celui qui reçoit les factures porte la pastille « Titulaire ». |
| Admin | Tous les projets (Admin de chacun), les membres et les invitations. |
| Facturation | Les factures et la consommation ; aucun projet. |
| Membre | Seulement les projets qui lui sont ouverts, avec un rôle par projet. Sa pastille dit « Membre · N projets ». |

## Rôles sur un projet

Le moindre privilège : donne le rôle le plus bas qui suffit. La même règle s’applique partout : console, assistant et MCP, dépôt git, CLI (`poad link`, `poad push`), API de poad.io.

| Geste | Production | Autres environnements |
| --- | --- | --- |
| Voir le projet, ses environnements, déploiements, journaux et membres ; ouvrir la console (en lecture seule si rien d’autre n’est permis) ; `git clone` et `git fetch` | Lecture | Lecture |
| Travailler sur l’environnement : déployer, `git push`, charger une branche, seeds, applications, fusionner vers lui, console en écriture | Mainteneur | Développeur |
| Secrets : clés, mot de passe de la base, jeton du stockage, export, jetons de déploiement | Mainteneur | Développeur |
| Environnements : créer, supprimer, mettre en pause, reprendre, renommer, recloner, mettre à jour l’engine | Mainteneur | Mainteneur |
| Mise en ligne : approuver, planifier, annuler, revenir en arrière, redéployer (par défaut, voir plus bas) | Mainteneur | Mainteneur |
| Réglages du projet : nom, options, pause, infrastructure, version | Mainteneur | Mainteneur |
| Supprimer ou déplacer le projet, relier une forge (GitHub, GitLab, Bitbucket), révoquer un poste, membres du projet | Admin | Admin |

Chaque case donne le rôle minimum : un rôle plus haut a le même droit. Ce que la matrice ne nomme pas est réservé à l’Admin du projet.

- **Lecture** : la console s’ouvre en lecture seule (pastille « Lecture seule ») ; l’éditeur SQL lit sans rien modifier.
- **Développeur** : travaille sur les environnements ; la production s’ouvre en lecture seule et sa branche lui est fermée au push.
- **Mainteneur** : met en production, gère les secrets et les environnements.
- **Admin du projet** : tout, y compris le supprimer. Le Propriétaire et les Admins de l’organisation sont Admin de tous les projets.

## Inviter

1. Organisations › Membres › Inviter : l’adresse, le rôle et, pour un Membre, ses projets avec un rôle chacun.
2. La personne reçoit un lien valable 7 jours, utilisable une seule fois. Tant qu’elle n’a pas accepté, tu peux Renvoyer ou Annuler.
3. Sans compte, elle le crée depuis le lien : il est actif tout de suite, sans liste d’attente. Avec un compte, elle se connecte avec l’adresse invitée et accepte.

Choisis les projets d’une personne dès l’invitation (facultatif ; sans projet, elle ne voit rien), « Projets » sur sa ligne les change ensuite ; menu ⋯ d’un projet › Membres montre qui a accès, avec quel rôle et d’où il vient, et un Admin y change un rôle. La console du projet a la même vue (Membres, dans les Réglages) ; depuis l’IA : project_members_list, project_member_role_set (confirmation exigée). Le bandeau en haut de poad.io montre une invitation en attente ; fermé, la cloche la garde.

## Retirer quelqu’un

Membres › Retirer coupe tout de suite : accès aux projets, postes liés au CLI, sessions git, jetons MCP qu’elle a créés, consoles ouvertes. Son historique reste signé de son nom. Retirer un projet d’un Membre (Accès › Aucun accès) coupe de la même façon, pour ce projet seulement.

## Propriétaires et transfert

Il reste toujours au moins un Propriétaire : le dernier ne peut ni partir ni changer de rôle. Le **Titulaire** (pastille « Titulaire ») reçoit les factures ; il change par Membres › Transférer : la personne choisie accepte ou refuse.

## Équipes

Une **équipe** est un groupe nommé de membres (par exemple « Front » ou « Données ») qui porte un rôle sur un ou plusieurs projets. Une personne a le rôle le plus fort entre son rôle direct et ceux de ses équipes : retirer quelqu’un d’une équipe ne lui retire que ce qu’il tenait d’elle.

- Organisations › **Équipes** : créer, renommer, supprimer (Propriétaire et Admin).
- Pour chaque équipe : ses membres, et ses projets avec un rôle chacun (Admin, Mainteneur, Développeur, Lecture).
- Un Membre voit les équipes dont il fait partie ; rien n’apparaît hors de l’offre Équipe.

## Branches protégées

Sur une branche protégée, **pas de push direct** : on pousse sa branche, puis on **propose** la fusion ; un Intégrateur la valide. Par défaut, dans une organisation Équipe, la branche de la production et celles des environnements durables sont protégées.

```bash
git push poad HEAD:main
# remote: la branche main est protégée : pas de push direct.
#         Pousse ta branche (git push poad HEAD:<branche>), puis « Proposer »
git push poad HEAD:feature/albums   # passe, puis console › Git › Fusionner › Proposer
```

- Console › Git › Dépôt › **Branches protégées** : ajouter un nom exact (`main`) ou un préfixe (`release/*`), retirer, revenir au défaut. Admin du projet seulement.
- La console de la production protégée refuse les gestes qui changeraient une déclaration (tables, rôles, fonctions, applications…) : fais-les sur un environnement, puis propose. Les données, fichiers et utilisateurs restent modifiables.
- La fusion faite par poad.io (bouton Envoyer d’un Intégrateur, `poad merge`, MCP) passe : elle déploie comme un push. Depuis l’API ou le MCP aussi, valider une fusion vers une branche protégée exige le rôle Intégrateur ; le MCP agit avec les droits de la personne qui a créé son jeton.
- En production protégée, l’éditeur SQL ne fait que lire et le dit : passe sur une branche, puis fusionne. Un Admin peut retirer la protection (Git › Dépôt › **Protéger la production**), après confirmation ; un encart rouge le rappelle alors sur l’Accueil et dans l’éditeur SQL.

## Intégrateurs et Responsables des mises en ligne

Deux droits par projet, donnés à des personnes ou à des équipes. Par défaut, les Mainteneurs et les Admins les ont ; dès qu’on nomme quelqu’un, seuls les titulaires nommés (et les Admins du projet, toujours) les gardent. Une **exception par environnement** remplace les titulaires du projet pour cet environnement.

| Droit | Ce qu’il permet |
| --- | --- |
| Intégrateur | Valider une fusion dans une branche protégée : accepter une demande « Proposer », ou envoyer directement. |
| Responsable des mises en ligne | Approuver, planifier, annuler un déploiement en attente, revenir en arrière, redéployer. La production reste un GO manuel. |

- Console › Git › Dépôt › **Droits** : choisir les titulaires, ajouter une exception pour un environnement ; chacun y voit ses propres droits environnement par environnement.
- Un refus le dit clairement (« Intégrateur requis : propose la fusion ») ; chaque changement et chaque refus est au puits des journaux de poad.io.
- Le serveur MCP lit tout cela (`team_rights`, `git_merge_requests`) et peut proposer une fusion (`git_merge_request_open`) ; il ne change ni la protection ni les droits.

## Casquettes : Product Owner et Scrum Master

Une casquette s’ajoute au rôle d’une personne sur un projet ; elle ne donne **aucun droit technique**. Un Admin du projet les attribue dans Git › Dépôt › Casquettes (organisations Équipe).

- **Product Owner** : priorise et accepte. Son **OK** peut être exigé avant une mise en ligne : réglage « OK exigé » pour tout le projet, avec une exception par environnement (Exigé, Pas exigé, Comme le projet).
- Exigé et pas encore donné : le GO (Déployer, Programmer) est refusé (`po_ok_required`). Le Product Owner clique **Accepter** sur le déploiement en attente (Git › Déploiements) ; ensuite le Responsable des mises en ligne donne le GO.
- **Scrum Master** : anime les sprints, aucun droit technique.

> poad n’a pas encore de module de tâches ni de sprints : les casquettes s’affichent et l’OK du Product Owner peut être exigé, rien de plus pour l’instant.

Tout passe au [journal](https://docs.poad.io/0.93/fr/journaux/) : `project_hats_changed`, `project_po_gate_changed`, `deploy_po_ok`, `deploy_po_ok_missing`. L’outil MCP `team_rights` les lit ; l’OK ne se donne jamais par le MCP.

## Plusieurs comptes sur une machine

```bash
poad login            # ajoute un compte
poad link --account marc@example.com
poad whoami           # le compte de ce dossier
poad logout marc@example.com
```

Une adresse = un seul compte, quelle que soit la façon de se connecter (mot de passe, Google, GitHub). Un fournisseur qui ne certifie pas l’adresse ne peut pas rejoindre un compte existant.

Pour que les personnes se connectent avec le compte de l’entreprise, voir [SSO d’entreprise](https://docs.poad.io/0.93/fr/equipe/sso-entreprise/).
