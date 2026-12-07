# valentinratigniet-byte.github.io

Source du site vitrine du portfolio, servi par GitHub Pages :
**https://valentinratigniet-byte.github.io/**

Une page HTML statique (`index.html`), CSS et un peu de JavaScript intégrés, sans build ni dépendance.
Le contenu est lisible sans JavaScript ; le script ajoute seulement les onglets par métier et les filtres.
Polices Source Serif 4 et Source Sans 3 hébergées dans `fonts/` : aucun appel à un service tiers, aucun cookie.

Aucune donnée fabriquée : les chiffres reprennent ceux publiés dans le README de chaque dépôt.

## Liens directs par métier

À mettre dans une lettre de motivation : l'adresse ouvre directement le bon onglet.

- `https://valentinratigniet-byte.github.io/#controle-gestion`
- `https://valentinratigniet-byte.github.io/#data-analyst`
- `https://valentinratigniet-byte.github.io/#business-analyst`
- `https://valentinratigniet-byte.github.io/#data-engineer`

## Mettre à jour

- Ajouter un projet : copier un bloc `<details class="projet">` dans `#liste`, avec ses métiers dans `data-cat`
  (`cg`, `da`, `ba`, `de`, `ia`) ; les compteurs des filtres se calculent seuls.
- Changer les projets mis en avant : un bloc `<article class="vedette">` dans le panneau du métier.
- `PRODUCT.md` décrit à qui s'adresse le site et ce qu'il doit tenir.
