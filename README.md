# 💐 Bouquet en nuage de points

Un bouquet 3D généré **entièrement par code** (~250 000 points), en JavaScript + WebGL, sans aucune dépendance.

![aperçu](preview.png)

## Ce qu'il y a dedans
- un papier d'emballage rose plissé, avec ruban et nœud
- des roses (pétales en spirale d'or) et des lys stargazer (taches, étamines, anthères)
- des feuilles vertes qui dépassent du bord
- un papillon bleu qui vole autour en battant des ailes
- une animation d'apparition : la « poussière » de points se rassemble de bas en haut

## Lancer
Ouvre simplement `index.html` dans un navigateur (WebGL requis).

Contrôles : **glisser** pour tourner · **molette** pour zoomer · **R** ou double-clic pour rejouer l'animation.

## Mettre en ligne avec GitHub Pages
1. Pousse `index.html`, `README.md` et `preview.png` dans un dépôt.
2. *Settings → Pages → Deploy from a branch → `main` / root*.
3. Ton bouquet est en ligne à `https://<ton-pseudo>.github.io/<nom-du-depot>/`.

## Personnaliser
Tout est au début du script de `index.html` :
- `SEED` : change la graine pour obtenir un autre bouquet
- `ROSE_PALETTES` : couleurs des roses
- `buildLily(...)` / `buildRose(...)` : taille et nombre de points par fleur
- `i%5===2` dans `buildFlowers` : fréquence des lys

## Crédit
Inspiré d'une vidéo TikTok de @halilcolak.dev (version Python/NumPy). Ce code est une recréation originale en JavaScript, écrite sans accès à son code.
