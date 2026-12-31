# Architecture de esam-picture

Document pour un développeur qui découvre le projet. Les consignes données à l'assistant de code sont dans `CLAUDE.md` et renvoient ici.

## 1. Vue d'ensemble

Un seul fichier, `index.html` (HTML, CSS et JavaScript ES2017 dans une fonction englobante), aucune étape de construction, aucune dépendance en ligne : les polices sont dans `vendor/`, le logo est embarqué en base64. Tout le traitement (décodage, recadrage, couleurs, flous, composition, export JPEG) se fait dans le navigateur avec l'API canvas 2D.

```
Téléphone ou PC ──► index.html ──► photos choisies (galerie, fichiers, dossier de travail)
                                   ou images extraites d'une vidéo (élément <video> + canvas)
                                   ──► aperçu interactif ──► JPEG + fiche JSON
```

## 2. Carte de `index.html`

Le CSS vient en premier (couleurs de la charte puis rôles sémantiques dans `:root`, mode sombre ; voir la section 5), puis le HTML (accueil, pellicule, scène, onglets, panneau, dialogue vidéo), puis le script. Chaque section du script porte un commentaire d'en-tête `/* ---------- nom ---------- */`.

| Section | Rôle | Fonctions d'entrée |
|---|---|---|
| utils | Échappement, slug, pluriels, aléa déterministe, icônes dessinées, toast (avec action « Annuler », ou erreur qui reste jusqu'à sa fermeture), téléchargement, texte multiligne | `esc`, `slug`, `pl`, `rng`, `icon`, `toast`, `toastErr`, `download`, `wrapLines` |
| modèle | État `S`, formats, filtres, fiche `cfg` par défaut, lecture tolérante d'une fiche, cadre maximal, historique d'annulation par photo | `newCfg`, `defLayer`, `applyCfg`, `fixCadre`, `persist`, `restoreCfg`, `undo`, `redo`, `undoMany`, `syncUndo` |
| chargement | Décodage (orientation EXIF), image de travail, vignette, ajout à la pellicule, avancement, glisser-déposer, fichiers illisibles nommés dans un seul message | `decode`, `addPhotos`, `takeFiles`, `takeFiches`, `progress`, `showMain` |
| dossier de travail | `showDirectoryPicker` (Chrome, Edge) avec reprise par IndexedDB, repli `webkitdirectory`, écriture des fiches et des exports | `openDir`, `walkDir`, `importFolder`, `writeInDir`, `scheduleFicheWrite` |
| rendu : base | Rotation, recadrage, mise à l'échelle, couleurs par pixel (tables par canal, saturation, teinte, vignettage) | `baseCanvas`, `applyColor`, `colorParams` |
| rendu : montage | Composition avec d'autres photos chargées : bandeaux (bandes égales, cadre et étiquette par bande) ou superposition (photo posée en transparence, mode de fusion, fenêtre aux bords fondus) ; photos manquantes remplacées par un panneau | `readMontage`, `fixMontage`, `paneRects`, `montageCanvas`, `drawBandes`, `drawFusion`, `prepCanvas`, `heatCanvas`, `fusionBox`, `fenetreBox` |
| rendu : flous | Zones converties dans le repère de sortie ; doux, pixelisé, dynamique ; masque aux bords fondus | `applyBlurs`, `blurredCanvas`, `downUp` |
| rendu : calques | Logo (cartouche ou seul), titre, texte, légende, flèche et cercle au crayon, éléments de cadre (signature, montagne, biais, coin, carte) ; boîte de chaque calque | `drawLayer`, `drawBrand`, `textBlock`, `drawLegende`, `drawFleche`, `drawCercle`, `drawForme`, `drawCoin`, `drawSignature`, `drawCarte`, `pencil`, `renderAll` |
| aperçu | Vue « cadre » (photo entière + cadre) ou « sortie » (image finale + poignées) ; `V` décrit l'espace courant | `draw`, `drawOutView`, `drawCropView`, `layoutCanvas` |
| interactions | Un doigt : déplacer ou poignée (taille, rotation, largeur ; posées juste hors de la boîte et ramenées dans l'image, `handlePts`) ; deux doigts : pincement ; molette ; clavier (flèches, Ctrl+Z, Ctrl+Y, Échap) ; grille magnétique des calques ; double toucher = saisie du texte ; dans Montage : la photo d'une bande suit le doigt (son cadre va dans l'autre sens), la photo superposée ou sa fenêtre se manipule comme un calque | `curObj`, `pick`, `applyGesture`, `applyWidth`, `snapLayer`, `drawGrid`, événements `pointer*` |
| pellicule et panneaux | Vignettes (une pastille d'état : modifiée, exportée), sélection, onglets (rôles ARIA, flèches) ; un panneau par onglet reconstruit par `renderPanel` (le focus est rendu au même bouton ou curseur), gestionnaires délégués sur `#panel` ; dans Calques, le réglage du calque choisi (`#leditor`) vient en tête du panneau ; composants de panneau : `seg`, `chips`, `swatches`, `range`, `btn`, `acts`, `sec`, `grp`, `field` | `renderFilm`, `select`, `setTab`, `renderPanel`, `layerEditor`, `revealEditor`, `focusEditor` |
| export | Rendu plein format dans un cache à part, JPEG 92 %, métadonnées ESAM à la place de celles d'origine, dossier ou téléchargement, partage, export groupé | `renderExport`, `withMeta`, `exifSeg`, `xmpSeg`, `exportPhoto`, `sharePhoto`, `exportAll` |
| vidéos | Pellicule, dialogue `#vdlg`, capture de l'image courante en pleine résolution | `addVideos`, `openVideo`, `videoThumb` |

Conventions du script : rendu par `innerHTML` et gabarits avec `esc()` sur toute valeur venant des données ; gestionnaires posés une fois sur les conteneurs, lisant des attributs `data-*` ; fonctions déclarées, état en `const`/`let`.

## 3. Modèle de données

`S.photos[]` : `{id, name, path, file, key, w, h, img, thumb, cfg, cache, modified, exported, hist, redo}`. `hist` est la pile des fiches successives (60 au plus, en JSON) alimentée par `persist` ; `undo` et `redo` relisent une fiche par `applyCfg`. `img` est un canvas de travail (côté long 2560 px au plus), `key` = nom, taille et date du fichier (clé localStorage). `S.videos[]` : `{id, name, path, file, url, thumb, n}`.

`cfg`, la fiche de configuration (exportée telle quelle en JSON, `version: 1`) :

```
format     carre | portrait | story | paysage | large | original
rotation   0 | 90 | 180 | 270
cadre      {x, y, w, h} en fraction de l'image source (tournée) ; ratio imposé par le format (fixCadre)
couleur    {lum, contraste, sat, temp, vignette} de -100 à 100
filtre     aucun | esam | nb | chaud | froid | vif | doux | vintage (préréglage ajouté aux réglages)
flous      [{id, forme: ellipse|rect, mode: doux|pixel|dynamique, force: 1..3, x, y, w, h, angle}]  fractions de la source
calques    [{id, type, x, y, s, rot, ...}]  x, y en fraction de l'image de sortie, s échelle, rot en degrés
             logo {mode: cartouche|logo}   titre, texte {texte, couleur, fond: ombre|contour|bande|boite|aucun}  texte {larg}
             legende {animal, date (AAAA-MM-JJ), secteur, couleur}   fleche {couleur, epais}   cercle {couleur, epais, ar}
             signature {texte, couleur}   montagne, biais {couleur, ar, op, miroir}   coin {coin: hg|hd|bg|bd, couleur}
             carte {texte, couleur, style: barre|plein, ar}
montage    {mode: aucun|bandes|fusion, sens: v|h, sep, sepCouleur, bandes, fusion}  composition avec d'autres photos chargées
             bandes [{src, cadre, etiquette}]  src = nom de fichier de la photo (null : la photo elle-même), cadre en fraction
               de la source de cette photo au ratio de la bande (bandes égales, côte à côte si sens v, empilées si h)
             fusion {src, x, y, s, rot, op, mode: fondu|eclaircir|ecran|chaleur, seuil, fenetre}  photo posée sur la base :
               x, y en fraction de la sortie, s = largeur / largeur de sortie ; fenetre {forme: non|rect|ellipse, x, y, w, h,
               fondu, contour} en fraction de la photo superposée (elle suit son alignement)
grille     {aimant, n: 6|12|24}  grille magnétique des calques (pas carré W/n) ; la dernière valeur choisie sert de défaut
meta       {auteur, droits, description}  métadonnées écrites dans le JPEG exporté ; auteur et droits choisis en dernier servent de défaut
```

Le titre ne revient à la ligne qu'aux retours saisis (sa taille ne dépend que de `s`) ; le texte revient à la ligne dans une zone de largeur `larg` (fraction de W), indépendante de `s`. Le coin est recalé dans son angle à chaque rendu (`placeCoin`). Les champs commençant par `_` (`_box`) sont des données de travail, exclues de la fiche (`noPriv`).

Une fiche se lit par `applyCfg`, qui tolère les champs absents ou inconnus. Dans un dossier de travail, la fiche de `Photo.jpg` est `Photo.jpg.esam.json` à côté d'elle.

Le montage désigne les autres photos par leur nom (`src`, comparé au chemin puis au nom des photos chargées) ; chaque photo du montage est rendue avec les couleurs de sa propre fiche. Une photo absente donne un panneau « Photo manquante ». Avec le nommage DJI (`_W` vue large, `_Z` zoom, `_T` thermique), les bandes et la photo superposée sont proposées d'office (`kindOf`, `siblings`), avec des étiquettes par défaut. En bandeaux, le cadre de la fiche (`cadre`) n'est pas utilisé et les zones de flou sont en fraction de l'image de sortie (`cropRef`).

## 4. Pipeline de rendu

`renderAll(ctx, p, W, H, cw, ch)` dessine dans un repère de sortie W x H (l'appelant applique l'échelle) :

1. `baseCanvas` : la photo seule (`ownCanvas` : source tournée, recadrée, mise à l'échelle cw x ch, puis `applyColor`, cache par clé format + cadre + rotation + couleur + filtre + taille) ou le montage (`montageCanvas`, clé étendue au montage et aux fiches des photos référencées). Bandeaux : chaque bande est un recadrage de sa photo (`paneCanvas`) ; superposition : la photo superposée entière, tournée et colorée (`prepCanvas`, côté long limité à deux fois la base), dessinée dans un calque cw x ch avec sa transformation, masquée par la fenêtre (forme réduite puis adoucie par `downUp`), puis composée avec l'opacité et le mode (`globalCompositeOperation` : lighten, screen ; chaleur = alpha par luminance, `heatCanvas`). Les rendus intermédiaires sont gardés dans `p.cache.preps` (huit au plus).
2. `blurredCanvas` : les zones de flou appliquées sur la base (cache par la liste des zones).
3. Les calques dans l'ordre de la liste, chacun dans son repère (translation, rotation, échelle) ; `drawLayer` mémorise la boîte `_box` pour les poignées et la détection du doigt.

Les tailles des calques sont en unités `u = W/1080` : un même calque a la même proportion quel que soit le format. L'aperçu rend dans un canvas de la taille de l'écran (au plus W), l'export dans un canvas W x H ; les deux passent par les mêmes fonctions, avec le même aléa (`rng(hash(id))`) pour les tracés au crayon.

Métadonnées : le JPEG encodé par le canvas ne reprend rien de la photo d'origine (ni EXIF, ni GPS, ni date, ni appareil). `withMeta` retire en plus tout segment APP1 à APP15 et commentaire, puis écrit un EXIF (Artist, Copyright, Software, ImageDescription, en ASCII sans accents, Orientation 1) et un XMP (dc:creator, dc:rights, dc:description, xmp:CreatorTool, en UTF-8). Aucune date, aucun lieu. Les images extraites d'une vidéo passent par le même traitement.

Flous sans `ctx.filter` : la région est réduite en plusieurs passes puis remontée (`downUp`), ce qui approche un flou gaussien ; le pixelisé remonte sans lissage ; le dynamique superpose la région décalée le long de l'orientation. Le masque est la forme pleine légèrement réduite puis adoucie par `downUp`, d'où des bords fondus proportionnels à la zone.

## 5. Interface

Mode de travail (impeccable) : Operate. L'aperçu collant et les six onglets suivent l'ordre du rendu ; l'onglet Export commence par le bouton d'export.

- Couleurs : les composants ne lisent que des rôles `--color-[élément]-[priorité]-[état]` (`--color-text-secondary`, `--color-border-control`, `--color-bg-fill-selected`...), eux-mêmes posés sur les couleurs de la charte (`--ink`, `--bg`, `--blue`, `--yellow`...). Le mode sombre ne redéfinit que les couleurs de la charte. Pas de couleur écrite en dur dans une règle de composant ; les poignées et repères dessinés dans le canvas gardent leurs couleurs fixes (ils sont posés sur la photo).
- Séparation : par l'espace et un titre de section (`sec`), sans carte ni cadre ; les seules bordures sont celles des champs, des boutons, du focus et de la sélection (contraste 3:1 au moins, `--edge`). Les listes sont séparées par un filet.
- Choix : exclusif et court = piste segmentée à colonnes égales (`seg`) ; long ou variable = pastilles (`chips`) ; couleur = pastilles rondes (`swatches`). La sélection est un fond bleu cerné d'encre, portée par `aria-pressed`.
- Actions : `btn` (contour), un seul `btn primary` par écran ; un groupe de boutons est une grille à colonnes égales (`acts`, classe `actions`). Toute cible tactile fait 44 px au moins (`ib` pour un bouton icône, pastille de couleur de 30 px dans une zone de 44 px).
- Textes : une aide tient sur une ligne ; une erreur dit la cause et la façon d'en sortir, et reste affichée (`toastErr`) ; toute suppression propose « Annuler ».
- Mouvement : transitions de couleur et d'opacité seulement, coupées avec `prefers-reduced-motion`.

## 6. Tests

`node tests/test_fumee.mjs` : sert le dossier par HTTP, fabrique deux photos et une vidéo WebM dans le navigateur, puis en 390x844 (tactile) et 1400x900 : chargement, formats, zoom et déplacement du cadre, filtre et curseur de couleur, trois zones de flou, six calques, cinq éléments de cadre, saisie du texte à l'ajout, déplacement d'un calque à la souris, aimantation sur la grille et désactivation, montage (bandeaux : choix et cadrage d'une bande à la souris, étiquette, bandes empilées ; superposition : opacité, déplacement de la photo superposée, fenêtre ovale déplacée, export du montage avec son suffixe), export JPEG (nom, dimensions et métadonnées vérifiés : la photo de test porte un EXIF de téléphone avec auteur, date et GPS, absents de l'export), export de la fiche, reprise de la fiche dans une page vierge, extraction d'une image de vidéo, puis parcours et états : fichier illisible (message qui reste), montage avec une seule photo, suppression et « Annuler », bouton Annuler, Ctrl+Z et Ctrl+Y, légende sans nom signalée à l'export, Échap, état « Exportée », retrait de la dernière photo et son annulation, cibles tactiles de 44 px et absence de défilement horizontal dans chaque onglet. Captures dans `tests/captures/` (ignorées par git).

## 7. Changelog

- 0.5 (2026-12-31) : interface revue. Annulation partout (bouton dans l'en-tête, Ctrl+Z, « Annuler » après une suppression, un retrait ou une copie de réglages). L'onglet Export commence par « Exporter la photo », confirme l'export et signale une légende sans nom. Accueil plus court, glisser-déposer des fichiers sur PC, avancement du chargement, erreurs qui restent affichées et disent comment en sortir. Formats en grille avec leur silhouette, choix en pistes segmentées, boutons de même largeur, cibles tactiles de 44 px, contrastes relevés, panneaux sans cadres imbriqués, aides d'une ligne. Dans Calques, la liste suit l'ordre d'empilement (le dessus en haut). Poignées posées hors de l'élément, pour ne plus masquer un petit calque. Navigation au clavier dans les onglets, Échap referme un réglage.
- 0.4 (2026-10-30) : onglet Montage. Bandeaux : plusieurs photos (vue large, zoom, infrarouge) sur une même image, côte à côte ou empilées, chaque bande cadrée au doigt avec une étiquette, séparateur réglable. Superposition : la photo infrarouge posée en transparence sur la photo et alignée dessus (déplacement, zoom, rotation fine, opacité, modes fondu, éclaircir, lumière, chaleur), limitée au besoin à une fenêtre rectangle ou ovale aux bords fondus. Photos DJI (_W, _Z, _T) proposées d'office.
- 0.3 (2026-10-29) : les photos exportées et les images extraites des vidéos ne contiennent plus aucune métadonnée d'origine (localisation, date, auteur, appareil) ; elles portent à la place les métadonnées ESAM (auteur, droits, description facultative), réglables dans l'onglet Export.
- 0.2 (2026-10-28) : grille magnétique pour les calques (large, moyenne, fine ou désactivée) ; éléments de cadre : signature ESAM, montagne, biais, coin aux bandes ESAM, carte ; le réglage du calque choisi s'affiche en haut du panneau, la saisie du texte s'ouvre à l'ajout ou d'un double toucher ; le titre ne revient plus à la ligne tout seul, le texte a une largeur de zone réglable (poignée blanche).
- 0.1 (2026-10-28) : première version : photos de la galerie, des fichiers ou d'un dossier de travail ; extraction d'images d'une vidéo ; cadre aux formats des réseaux ; couleurs et filtres ; flous doux, pixelisé, dynamique ; logo, titre, texte, légende, flèche, cercle ; export JPEG, partage, fiche de configuration JSON.
