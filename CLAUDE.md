# Consignes pour Claude Code

Projet : préparation des photos d'intervention de l'ESAM (secours animalier en montagne) pour les réseaux sociaux. Utilisateur principal : Julien ; destinataires des sorties : l'équipe communication. Toute l'interface, les messages et la documentation sont en français. Projet frère de `esam-rush` (même charte, mêmes conventions).

**Lire d'abord `docs/ARCHITECTURE.md`** : carte de `index.html`, modèle de données (`S`, la fiche `cfg`), pipeline de rendu, interactions, tests.

## Règles à chaque changement

- **Tirets** : jamais de tiret cadratin (U+2014) ni demi-cadratin (U+2013), ni dans le code, ni dans les textes, ni dans les noms de fichiers. Tiret simple uniquement (dans le code, les écrire en échappement (`\u2014` en JavaScript) quand il faut les détecter). Vérifier avant chaque commit :
  `python3 -c "import sys;[print(f, open(f,encoding='utf-8').read().count(chr(0x2014))+open(f,encoding='utf-8').read().count(chr(0x2013))) for f in sys.argv[1:]]" index.html README.md CLAUDE.md docs/ARCHITECTURE.md tests/test_fumee.mjs sw.js manifest.webmanifest`
- **Version** : à chaque changement livré, incrémenter `APP_VERSION` dans `index.html` **et `VERSION` dans `sw.js`** (même numéro : c'est le changement de `sw.js` qui fait proposer la mise à jour aux appareils qui ont l'appli hors ligne ; le test le vérifie), et ajouter une ligne au Changelog de `docs/ARCHITECTURE.md` (succincte, orientée utilisateur). Un fichier ajouté dont l'appli a besoin hors ligne va aussi dans la liste `FICHIERS` de `sw.js`.
- **Fiche de configuration** : tout nouveau réglage va dans `cfg` (et donc dans le JSON exporté), avec une valeur par défaut dans `newCfg` ou `defLayer`, et une lecture tolérante dans `applyCfg` (une fiche ancienne doit rester lisible).
- Même rendu à l'aperçu et à l'export : tout ce qui est dessiné passe par `renderAll` (tailles en unités `u = W/1080`), l'aléa des tracés au crayon est déterministe (`rng(hash(id))`). Pas de `ctx.filter` (absent sur Safari) : les flous se font par réductions successives.
- Mobile d'abord (téléphone en portrait, gestes au doigt, scène collante), mais la mise en page PC exploite l'écran large (grille `@media (min-width:1100px)`). Respecter la charte ESAM de `index.html` (Anton, Montserrat, couleurs de `:root`).
- Pas de framework, pas de build : `index.html` reste un seul fichier (ES2017, une fonction englobante). Les bibliothèques tierces vont dans `vendor/` avec leur version dans le nom de fichier.
- Rien n'est envoyé sur Internet : tout le traitement reste dans le navigateur.

## Points délicats déjà rencontrés

- Photos de téléphone : orientation EXIF appliquée par `createImageBitmap(file, {imageOrientation:"from-image"})`, repli sur `<img>`. L'image de travail est limitée à 2560 px de côté long (mémoire sur téléphone) ; l'export relit le fichier d'origine (`q.hi`, le temps du rendu, 4096 px de côté long au plus : canvas d'iPhone) quand elle manque de pixels, et `drawRotated` reste le seul endroit où une photo est dessinée.
- Les zones de flou et les zones au lasso des couleurs conservées sont en fraction de l'image source (elles suivent le contenu si le cadre change, et tournent avec la photo) ; les calques en fraction de l'image de sortie (ce sont des éléments de composition).
- Sur téléphone, l'aperçu doit rester visible pendant les réglages : `.left` (scène + onglets) est collant sous l'en-tête, 46 % de la hauteur au plus.
- Un objet déjà sélectionné garde la main s'il est sous le doigt (sinon on prend l'objet du dessus) : indispensable quand plusieurs calques se superposent au centre.
- Le cache de rendu (`p.cache.base`, `p.cache.blur`) est par taille : l'export rend dans un cache à part pour ne pas écraser celui de l'aperçu.
- Hors ligne : `sw.js` sert l'appli depuis son cache (cache d'abord). Pendant le développement, une page déjà visitée garde l'ancien `index.html` : rechargement forcé (Maj + recharger) ou outils du navigateur (Application, Service workers). Le service worker ne doit jamais faire de requête vers un autre domaine, et ne supprime que ses propres caches (`esam-picture-v...`), l'origine `julok35.github.io` étant partagée avec `esam-rush`.
- Accessibilité (0.22) : sur téléphone (`pointer:coarse`), toute nouvelle cible fait 44 px au moins, à 8 px de ses voisines, et réagit à l'appui ; un nouveau champ du panneau se pose dans un `.grp` dont le premier enfant est son `span.lbl` (`a11yPanel` en fait un `label for`), un curseur porte `data-unit` (valeur annoncée et piste remplie par `fillRange`) ; couleurs de focus, de bordure de champ et de rouge de texte : variables dérivées `--focus`, `--fline`, `--redtxt`. La section `accessibilite` du test le vérifie.
- Sobriété (0.23) : une règle de composant ne lit que des rôles `--color-[élément]-[priorité]-[état]` (jamais un hex ni une variable de charte : ajouter le rôle dans `:root` s'il manque) ; pas de boîte bordée dans le panneau (séparer par l'espace et un titre, un filet pour des rangées, un fond teinté pour un état) ; un seul `.btn.primary` visible par écran ; boutons d'un groupe dans `.actions` (colonnes égales), libellé d'une à trois mots sur une ligne ; aide d'une ligne (deux au plus sur téléphone), sans couper unité, conséquence ni cause d'erreur. La section `sobriete` du test le vérifie.
- Vidéos : le décodage est celui du navigateur ; les `.mov` HEVC d'iPhone ne se lisent pas partout (message à l'utilisateur, pas de conversion).

## Tester

- `node tests/test_fumee.mjs` après toute modification (Playwright et Chromium nécessaires). Regarder les captures dans `tests/captures/` (390x844 et 1400x900).
- Vérifier aussi un export réel : flous visibles aux bords fondus, logo et textes nets, dimensions exactes du format.
- `--only <motif>` n'exécute qu'une partie du test (`pwa`, `fiches`, `reference`, `telephone`...). L'export de référence (`tests/reference/reference.jpg`) doit rester identique : si un changement de rendu est voulu, le régénérer avec `node tests/test_fumee.mjs --only reference --maj-reference`, le regarder, et le commiter avec le changement. Une fiche ajoutée dans `tests/fiches/` doit avoir sa ligne dans `ATTENDUS` du test.

## Livraison

- Pousser sur `main` publie l'appli sur https://julok35.github.io/esam-picture/ (GitHub Pages, une à deux minutes).
