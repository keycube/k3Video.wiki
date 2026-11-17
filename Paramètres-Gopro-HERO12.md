# Objectif de la page
Définir les paramètres de captation de la GoPro HERO13 pour la réalisation des séquences vidéo POV (*Point of View*) du projet keycube.

L'objectif est d'obtenir une image de bonne qualité avec un champ de vision suffisamment large pour capturer simultanément les mains, le keycube et l'environnement. Les séquences serviront notamment à intégrer une interface virtuelle en postproduction.

# Accessoires utilisés
- Harnais de corps
- J-Hook (monture en plastique pour connecter la Gopro au Harnais
- Vis à caméra

[Exemple d'ensemble complet](https://www.amazon.ca/Sametop-Harness-Compatible-Session-Cameras/dp/B0C7ZG3VVY/ref=asc_df_B0C7ZG3VVY?mcid=0e34be12427d3aa09f08647e4ad9b972&tag=googleshopc0c-20&linkCode=df0&hvadid=706724917104&hvpos=&hvnetw=g&hvrand=4235309176568052406&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9000344&hvtargid=pla-2188534278680&psc=1&hvocijid=4235309176568052406-B0C7ZG3VVY-&hvexpln=0&gad_source=1)

<img width="652" height="647" alt="image" src="https://github.com/user-attachments/assets/a37e5fe2-5dd0-450f-9a41-ac02cda6744b" />


# Paramètres de captation

| Paramètre | Configuration | Justification |
|---|---|---|
| Résolution | 4K | Permet d'obtenir une image détaillée et offre une flexibilité pour le recadrage en postproduction. |
| Fréquence d'images | 24 FPS | Offre un rendu cinématographique adapté aux vidéos promotionnelles. |
| Format d'image | 16:9 | Format standard adapté à la production vidéo. |
| Objectif numérique | SuperView | Offre un champ de vision très large adapté aux séquences POV. |
| Stabilisation | HyperSmooth | Réduit les vibrations et les mouvements brusques de la caméra. |
| Balance des blancs | Automatique | Permet de s'adapter aux changements d'éclairage pendant les prises de vues. |

# Choix du champ de vision pour test initiaux — SuperView

Différents champs de vision ont été considérés afin de déterminer lequel convenait le mieux aux séquences POV.

Le mode **SuperView** a été retenu pour les tests initiaux puisqu'il permet de capturer une portion importante de l'environnement tout en conservant les mains et le keycube dans le cadre.

_**Des tests plus approfondis nous ont permis de déterminer que le mode Hyperview est plutôt à privilégier :**_ Voir la page 
[[Angles de vue GoPro HERO12]] pour les test approfondis



<img width="797" height="449" alt="image" src="https://github.com/user-attachments/assets/e96923e9-3a16-44cb-a66c-44e94917ed4d" />

## Limitations 

- Il est nécessaire de tenir le cube un peu plus loin du corps que naturellement confortable, sinon le cube est trop près de la caméra.
- L'angle de vue avec le harnais place le cube au centre du champ de vison de la caméra.
<img width="798" height="445" alt="image" src="https://github.com/user-attachments/assets/98ad9e8f-a86b-4865-a61a-372df487a765" />


# Test — Rotoscopie pour améliorer la profondeur de l'interface

## Objectif : Vérifier s'il est possible de placer l'interface virtuelle derrière les mains et le keycube afin de renforcer l'illusion de profondeur.

**Procédure :**

- Duplication de la séquence POV sur une piste supérieure.

- Application de l'effet Rotoscoping dans Kdenlive.

- Création d'un masque autour des mains et du keycube.

- Superposition des différentes pistes pour placer l'interface derrière les éléments détourés.

**Observations :**

<img width="887" height="503" alt="image" src="https://github.com/user-attachments/assets/f2bf0db1-73fc-4c98-8523-1f1fdd0cbe3d" />


Le test a permis de créer une illusion de profondeur en faisant apparaître les mains et le cube devant l'interface virtuelle. Cependant, le détourage manuel manque de précision lorsque les mains sont en mouvement. Des zones indésirables demeurent visibles autour des contours.

L'animation du masque nécessiterait de nombreux ajustements à l'aide de keyframes, ce qui représente un travail considérable pour une courte séquence.

Conclusion :

La rotoscopie manuelle est techniquement réalisable dans Kdenlive, mais elle est peu adaptée à la production rapide de vidéos POV impliquant des mouvements complexes des mains. Une solution de masquage automatisé ou un repositionnement de l'interface serait préférable.

_**Il serait probablement idéal de simplement modifier l'angle de vue pour avoir le cube plus au bas de l'écran ou réduire la taille de l'interface graphique.**_
