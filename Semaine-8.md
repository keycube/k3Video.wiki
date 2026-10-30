# Objectifs de la semaine

- Tester quels logiciels de montage permettent de retirer une couleur d'une image. 
  -  Cet objectif est dans le but de valider si l'utilisation d'une page web pour l'écriture du texte avec l'effet "Typewriter" est faisable. 
  - La page web aurait inévitablement un fond d'une certaine couleur. Il faudra donc retirer cette couleur dans le logiciel de montage pour seulement garder les lettres.

- Faire les tests au format vertical et horizontal de capture vidéo. 
  - Déterminer l'accessoire idéal pour le format vertical
  - Déterminer si une vidéo capturé en horizontal peut être réutilisé en format vertical
  - Déterminer les settings vidéo idéal de la GoPro HERO13 pour la vidéo

- Commencer la page web d'affichage texte si le test de retrait de couleur est positif.
  - Repenser à son utilité réelle. Est-ce que un logiciel avec l'effet d'affichage texte "typewriter" est suffisant pour le projet?

# Objectif #1 : Retrait du fond de couleur d'une image contenant du texte

## Test #1 : vérifier si l'effet Chroma Key est disponible sur Shotcut

Chroma Key est un effet couramment présent ldans les logiciels de montage populaire.

Il s'agit de l'effet le plus commun pour retirer une couleur sur une image.

- L'effet Chroma Key est disponible dans la page "Filters" de ShotCut. 
<img width="528" height="1162" alt="image" src="https://github.com/user-attachments/assets/a3a6df42-4a7e-4a9f-a7df-9a1d435a98c2" />

- Pour un test initial, j'ai simplement mis une image contenant du texte avec un fond de couleur et tenter de retirer la coueleur nde fond à l'aide du Chroma Key.

Voici l'image avec le Chroma Activé
<img width="2263" height="1050" alt="image" src="https://github.com/user-attachments/assets/1a77e4d1-e4f4-4c0d-beae-b71b5c711b8c" />

Voici l'image une fois le Chrom Key activé
<img width="2406" height="1077" alt="image" src="https://github.com/user-attachments/assets/eb2b94eb-16d5-400f-9e39-65c664005455" />

## Résultat du test
On voit que le Chroma Key fonctionne pour retirer un fond bleu et ainsi conserver que le texte.

## Test #2 : Tester le chroma Key sur une vidéo de texte
- Le but de ce test est de voir si retirer le fond alors que texte est animé crée un problème au Chroma Key.

- Pour valider ce test, J'ai simplement fait un enregistrement d'écran de ma timeline Shotcut où j'ai fait une animation de texte avec un fond de couleur.
<img width="2187" height="882" alt="image" src="https://github.com/user-attachments/assets/f46ab6e4-e466-416a-bcab-dad2ff48b959" />

_** Le test fonctionne. Par contre, la clarté du texte est un peu réduite. On peut voir un peu de la couleur de fond encore autour des lettres**_

## Chroma Key Kdenlive
- L'effet [Chroma Key](https://docs.kdenlive.org/en/effects_and_filters/video_effects/alpha_mask_keying/chroma_key.html) est également disponible dans Kdenlive

<img width="794" height="446" alt="image" src="https://github.com/user-attachments/assets/439047ce-ca9f-40f2-a16e-4d53ad28fc42" />
<img width="698" height="195" alt="image" src="https://github.com/user-attachments/assets/bd2cd1d5-e51c-4b8e-ae04-86e6cc51786e" />

On voit que le résultat est similaire à celui de Shotcut : 
-  Les lettres manquent de définition
- Résidus de la couleur de fond autour des lettres

## Test avec plus gros texte

_**Le résultat est déjà plus concluant, on voit que les contours du texte sont déjà mieux définis.**_

### Pistes d'amélioration

- S'assurer d'enregistrer en 4k pour conserver la plus grande de qualité possible
  - La résolution de ce clip sur lequel le Chroma Key est utilisé est seulement de 1348 x 756 pixels
- Utiliser un fond vert, les chroma Key ont peut-être plus de facilité avec ceux-ci

<img width="620" height="143" alt="image" src="https://github.com/user-attachments/assets/5c7289b9-a4be-43b5-ac38-1becc4be4dc6" />

<img width="1388" height="777" alt="image" src="https://github.com/user-attachments/assets/9ff623a0-bee6-411a-8e70-a2df5c3db306" />












