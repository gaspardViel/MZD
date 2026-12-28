# Méthode

## Où vit quoi

Une information a **une seule source**. Ailleurs, on met un lien, jamais une copie.

| Contenu | Source |
|---|---|
| Socle durable : ton, charte, gouvernance, vocabulaire | Ce dépôt |
| Analyses, brouillons et décisions d'un projet | Le dépôt privé du projet |
| Ce que l'équipe modifie elle-même | Notion |
| Fichiers lourds, PDF, tableurs partagés | Drive |
| Échanges et décisions du quotidien | Slack et mail |
| Ce que le public doit savoir | Le site |
| Comptabilité réelle | Pennylane |

## Mener un projet

1. **Nommer la destination** en une ou deux lignes : à quoi on saura que c'est fini.
2. **Une carte, des tickets** : une issue `wayfinder:map` et ses sous-issues, une question par ticket. Le contenu sensible reste dans le dépôt privé du projet.
3. **Lire l'existant** avant de produire. Beaucoup de recherches ont déjà été faites.
4. **Trancher ou demander** : l'agent choisit seul ce qui est réversible et le note. Il demande pour une dépense, une personne, un engagement ou une publication.
5. **Clore** : la réponse en commentaire du ticket, une ligne dans la carte, puis la mise à jour de la source.

Un livrable est fini quand il est rédigé, validé par la personne qui pilote, et publié là où ses lecteurs le trouveront.

## Écrire une recherche

- La réponse d'abord, les preuves ensuite, les questions ouvertes à la fin.
- Chaque fait a sa source et sa date. Un point non vérifié porte ⚠️ et dit pourquoi.
- Un texte de loi se lit et se cite par le connecteur OpenLegi (Légifrance), pas par un résumé web. Le contenu des conventions collectives n'y est pas : garder ⚠️.

## Travailler dans les outils partagés

- Sur une page commentée ou modifiée par d'autres : lire les commentaires, puis faire des retouches ciblées. Ne jamais remplacer toute la page ni fermer le fil de quelqu'un.
- Archiver plutôt que supprimer.
- Les comptes Notion sont partagés : « créé par » n'identifie personne, et les notifications n'arrivent à personne.
- Dire les choses par ce qu'on y fait, pas par le nom de l'outil ou de la base.

## Données sensibles

- Une ligne `Sensible : oui` en tête d'un fichier interdit d'en copier le contenu hors de son dépôt.
- RH, santé, salaires, coordonnées et accès ne sortent jamais de leur source, même résumés.
- Un mot de passe trouvé dans un document ne se recopie pas : on signale où il est à la personne qui pilote.

## Économiser le contexte

- Chercher par mots-clés avant d'ouvrir une page ou un fichier entier.
- Éviter `get_sub_issues` sur une grande carte, très coûteux ; préférer `gh api search/issues`.

## Garder ce dépôt propre

Avant d'ajouter une ligne : sera-t-elle encore vraie dans un an, sert-elle à plusieurs projets, peut-elle être publique ? Trois « oui », sinon elle va ailleurs. Une ligne devenue fausse se corrige ou se retire, sans historique dans le texte.
