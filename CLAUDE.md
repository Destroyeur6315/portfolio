# Portfolio de Romain Fillot

Site statique d'une page, en français, sans framework ni build : `public_html/index.html` et `public_html/assets/style.css`.

## À chaque modification

- CSS modifié : augmenter `style.css?v=N` dans `index.html`, sinon les visiteurs gardent l'ancienne version en cache.
- Contenu ou style modifié : mettre à jour la date du footer (attribut `datetime` et texte).
- Vérifier le rendu en thème clair, en thème sombre et sur mobile (point de rupture à 680px).

## Contenu

- Ne jamais inventer de compétence, de chiffre ou d'expérience : demander confirmation si l'information n'est pas déjà sur le site.
- Garder cohérents entre eux :
  - « En quelques chiffres » et le nombre de projets, ainsi que leurs badges (`status`, `status--live`) ;
  - les pastilles vertes (`chip--now`) et les technos du poste actuel et des projets en cours.
- Pour ajouter un projet, suivre le commentaire au-dessus de `#projets`.

## Style

- Sobre, typographie avant tout, une seule couleur d'accent (`--accent`). Seules les cartes projets ont leur propre couleur (`--brand`).
- Utiliser les variables CSS existantes plutôt que des couleurs en dur. Les couleurs du thème sombre sont définies à deux endroits (`prefers-color-scheme` et `data-theme="dark"`) : modifier les deux.
- Toute nouvelle animation doit être coupée dans le bloc `prefers-reduced-motion`.

## Git et déploiement

- Format des commits : `:emoji: type: message` en anglais, par exemple `:bug: fix: correct LinkedIn profile link`.
- Travailler sur une branche et passer par une PR : tout push sur `main` met le site en ligne.
- Seul le contenu de `public_html/` est publié.
