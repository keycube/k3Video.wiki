# Objectif

Ce tutoriel présente les différentes étapes nécessaires à la création d'une vidéo de vue en première personne pour le keycube, intégrant une interface virtuelle sur laquelle du texte apparaît progressivement en fonction des interactions de la personne utilisatrice avec l'appareil.

L'objectif est de proposer une méthode reproductible, accessible à une personne débutante en production vidéo et utilisant le logiciel _open source_ **Shotcut**.

# Nécessaires

## Matériel

- Un keycube
- Une caméra GoPro HERO12 ou une caméra équivalente
- Une carte mémoire
- Un ordinateur
- Un support de caméra d'action permettant une prise de vue en première personne
  - Harnais de corps
  - J-Hook (monture en plastique pour connecter la Gopro au Harnais
  - Vis à caméra
  - [Exemple d'ensemble complet](https://www.amazon.ca/Sametop-Harness-Compatible-Session-Cameras/dp/B0C7ZG3VVY/ref=asc_df_B0C7ZG3VVY?mcid=0e34be12427d3aa09f08647e4ad9b972&tag=googleshopc0c-20&linkCode=df0&hvadid=706724917104&hvpos=&hvnetw=g&hvrand=4235309176568052406&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9000344&hvtargid=pla-2188534278680&psc=1&hvocijid=4235309176568052406-B0C7ZG3VVY-&hvexpln=0&gad_source=1)

## Logiciels

- Shotcut : logiciel de montage vidéo (gratuit et compatible macOS, Lunix et Windows) [Lien pour le télécharger](https://www.shotcut.org/download/)
- [L'interface web](https://keycube.github.io/k3Video/InterfaceWeb/) développée dans le cadre du projet keycube Vidéo

# Préproduction

## Définir le contenu de la vidéo

Avant de commencer le tournage, déterminer :

- La durée approximative (30-60 secondes)
- Le texte que vous voulez afficher dans l'interface virtuelle.
- Les interactions à effectuer avec le keycube.
- Le format de diffusion souhaité. (Vertical ou horizontal)

## Choisir le format de la vidéo

Deux formats principaux peuvent être utilisés :

| Format | Résolution finale | Utilisation |
| --- | --- | --- |
| Horizontal (16:9) | 1920 × 1080 | YouTube, site web, présentation |
| Vertical (9:16) | 1080 × 1920 | Shorts, Reels, TikTok |

- Le format doit idéalement être déterminé avant le tournage afin d'adapter le cadrage.

- Si vous voulez utiliser votre vidéo aux deux formats, utilisez le mode de vue le plus large de votre caméra. **(Hyperview pour la Gopro HERO12)**

## Préparer l'environnement de tournage

1. Choisir un environnement adapté au contenu de la vidéo
  - En extérieur
  - Bien éclairé
2. Préparer le keycube et les accessoires nécessaires

# Tournage de la vidéo POV

## Configurer la caméra

Configurer la GoPro HERO13 selon les paramètres recommandés.

| Paramètre | Valeur recommandée |
| --- | --- |
| Résolution | 4K |
| Fréquence d'images | 24 fps |
| Objectif numérique | HyperView |
|Stabilisation | Activé |
| Orientation | Selon le format souhaité |

Consulter également la page wiki consacrée aux [[Angles de vue GoPro HERO12]] pour obtenir davantage de détails.

## Installer la caméra

1. Fixer la caméra sur le support POV. **(Harnais de corps)**
2. Ajuster son orientation.
3. Placer les mains et le keycube devant la caméra.
<img alt="image" src="https://github.com/user-attachments/assets/066029ef-595a-4d09-b058-8effc6ce5984" />

## Vérifier le cadrage

1. Enregistrer une courte séquence de test
2. Visionner la séquence
3. Vérifier la visibilité des mains et du keycube
4. Vérifier l'espace disponible pour l'interface virtuelle
5. Ajuster l'angle de la caméra si nécessaire

**Exemple de cadrage adéquat**
- Bonne visibilité du keycube
- Espace suffisant au dessus du keycube pour afficher l'interface et le texte
<img alt="image" src="https://github.com/user-attachments/assets/defafc28-c521-4595-8c90-e896d6a13875" />


## Enregistrer la séquence finale

1. Démarrer l'enregistrement
2. Attendre quelques secondes avant de commencer les interactions
3. Manipuler le keycube en suivant le scénario prévu
4. Effectuer les mouvements de manière naturelle
5. Limiter les mouvements brusques si possible
6. Attendre quelques secondes avant d'arrêter l'enregistrement
7. Répéter la prise au besoin

# Création de l'interface virtuelle

## Accéder à l'interface web

1. Accéder à l'interface web de création de texte disponible [ici](https://keycube.github.io/k3Video/InterfaceWeb/)

**OU**

2. Accéder au dépôt du projet. [Dépôt keycube](https://github.com/keycube/k3Video) (Open source)
<img alt="image" src="https://github.com/user-attachments/assets/8e98506e-47ae-4385-a425-67c3712bc03e" />

2.1 Télécharger le dossier "Interface Web".
<img src="https://github.com/user-attachments/assets/35d4d9f2-416c-4e32-8621-85a518b73780" />

2.2 Ouvrir le fichier `index.html` dans un navigateur web.


## Configurer l'interface

1. Saisir le texte à afficher.
<img alt="4" src="https://github.com/user-attachments/assets/c1ce2da5-aab0-4900-b36b-dc3c10ddad4f" />
2. Configurer les paramètres d'apparence désirés.

- Vitesse d'apparition des lettres
- Police
- Couleur de police
- Couleur de fond
- Curseur
- Taille du texte
- Délais avant apparition du texte **(flexibilité en montage)**
- Délais après apparition du texte

<img alt="5" src="https://github.com/user-attachments/assets/64539af1-0d08-4d79-837b-178a230f29e9" />

4. Tester son fonctionnement avant l'enregistrement.
- Appuyer sur **"Type-it"** pour voir comment apparaîtera le texte
5. Sélectionner **"Record video"** et ensuite **"Type-it"** pour enregistrer l'interface.
<img alt="6" src="https://github.com/user-attachments/assets/0ddd1272-f658-4fc9-8a67-45fa120f3dbf" />

6. Télécharger la vidéo
<img alt="7" src="https://github.com/user-attachments/assets/ddcfa161-0848-4b63-beb7-abaae3657e99" />


# Préparation des fichiers

## Transférer les fichiers

Transférer la séquence POV de la caméra vers l'ordinateur et récupérer l'enregistrement de l'interface virtuelle.

## Organiser les fichiers

Il est recommandé de créer une structure de dossiers permettant de retrouver facilement les différents éléments du projet.

    keycube-video/
    ├── Sources/
    │   ├── POV/
    │   ├── Interface/
    │   └── Audio/
    ├── Projet/
    └── Exports/

# Montage vidéo dans Shotcut

## Créer un nouveau projet

1. Ouvrir Shotcut.
  - Cette page s'ouvre automatiquement au lancement du logiciel
<img alt="image" src="https://github.com/user-attachments/assets/46c630af-c152-46d3-aa75-a99a179f432a" />

2. Sélectionner l'endroit où vous voulez sauvegarder votre projet.
<img alt="image" src="https://github.com/user-attachments/assets/a1adf002-f812-43f0-9a0f-e5e3fcb5c0e5" />

3. Donner un nom au projet.
<img alt="image" src="https://github.com/user-attachments/assets/38b44e5c-88f7-430d-a600-cc9e9e13123c" />

4. Sélectionner le mode vidéo correspondant au format souhaité.
- **4K UHD 2160p 24 fps** (Format horizontal résolution 4k)
- **HD 1080p 24 fps** (Format horizontal résolution HD)
- **Social media**
  - > **Vertical HD 30 fps** (Format vertical pour réseaux-sociaux)
<img alt="image" src="https://github.com/user-attachments/assets/11447dda-8a4f-42d2-aa99-0037ef97b20d" />

5. Créer le projet en appuyant sur « Start ».
<img alt="image" src="https://github.com/user-attachments/assets/fcaff66e-3c5e-4758-9d41-040f8e329359" />

## Importer les fichiers

1. Sélectionne "Playlist"
<img alt="image" src="https://github.com/user-attachments/assets/81ec7917-8acd-4a3c-8428-931c164da1da" />

2. Déplacer le fichier contenant vos séquences dans la section **Playlist**
<img alt="image" src="https://github.com/user-attachments/assets/72778e70-3975-4a05-acb5-69de7c8205d6" />

3. Glissez la séquence que vous voulez dans la timeline. (Cela crée automatiquement la timeline)
<img alt="image" src="https://github.com/user-attachments/assets/76d66c0e-6051-4705-a754-9c3465ee73ff" />

## Créer une nouvelle piste vidéo

3. Ajouter une deuxième piste vidéo au-dessus de V1.
- Clic droit sur V1
<img alt="image" src="https://github.com/user-attachments/assets/98ed8d7b-1847-4acf-be99-91528d5dd0cb" />

- La piste V2 est créée

<img alt="image" src="https://github.com/user-attachments/assets/850e8650-937c-49e7-8898-8e49ed0be72d" />

4. Placer l'enregistrement de l'interface virtuelle sur la piste V2.
<img alt="8" src="https://github.com/user-attachments/assets/0c19f1b7-bdc7-435b-8513-70aa833a761c" />


**La piste V2 permet de superposer l'interface virtuelle à la séquence POV.**



## Découper la séquence POV À revoir

1. Identifier le début de la séquence à conserver.
2. Positionner la tête de lecture à cet endroit.
3. Utiliser la fonction de division du clip (raccourci S).
4. Supprimer la portion inutilisée.
5. Répéter l'opération à la fin de la séquence.
6. Retirer les autres portions inutiles au besoin.

## Retirer l'arrière-plan de l'interface virtuelle

1. Sélectionner le clip de l'interface sur la piste V2.
2. Ouvrir le panneau des filtres.
<img alt="9" src="https://github.com/user-attachments/assets/eb62df52-3110-446f-ac68-6630a62811ab" />

3. Ajouter le filtre « Chroma Key: Simple ».
<img alt="10" src="https://github.com/user-attachments/assets/11395735-ea37-4590-9431-22138c23d64d" />
<img alt="11" src="https://github.com/user-attachments/assets/90f80d8f-a5ee-4b5d-9440-91221a1cf50c" />


4. Sélectionner la couleur de l'arrière-plan à retirer.
- Appuyer sur la pipette.
- Appuyer sur le fond de couleur que vous voulez retirer.
<img alt="12" src="https://github.com/user-attachments/assets/4e493593-56b9-48d3-bf09-5350c13f6481" />


5. Ajuster la tolérance du filtre. (**Environ 65%** semble correcte pour éviter d'avoir encore de la couleur tout en restant visible)
Augmenter ou diminuer la valeur de "Distance" permet de retirer le fond de couleur
<img alt="14" src="https://github.com/user-attachments/assets/daed1bcd-7141-4440-b971-b8d4db25308c" />
<img alt="13" src="https://github.com/user-attachments/assets/412b0212-4083-409d-bc8c-601abe386f86" />


6. Vérifier qu'il ne reste aucun contour de couleur sur les lettres.
<img alt="15" src="https://github.com/user-attachments/assets/0909c9fe-ba16-4b0b-bdcb-e0859e62a939" />
<img alt="16" src="https://github.com/user-attachments/assets/8a3d05c3-7db5-4bd5-b181-905968a8b251" />

## Ajouter l'écran de l'interface
1. File -> Open other **(ctrl + shift + O)** raccourci clavier
<img alt="17" src="https://github.com/user-attachments/assets/7675fc48-b3da-4e8d-8fe1-eee340435ddd" />

2. Color
<img alt="18" src="https://github.com/user-attachments/assets/86927092-45ed-4c4a-b9ec-dab034bde324" />

3. Sélectionner la couleur d'interface désirée
<img alt="19" src="https://github.com/user-attachments/assets/b3f16daf-c199-4ff3-a876-fbbfeeb4349e" />

4. "Add to timeline" ajoutera automatiquement le fond de couleur à la timeline
<img alt="20" src="https://github.com/user-attachments/assets/44ce2924-5d9a-4a6b-9ab7-f21f28bb4bb1" />

5. S'assurer que le fond de couleur est au dessus de la vidéo POV et en dessous du texte

├── V3(Texte de l'interface)

├── V2(fond de couleur)

├── V1(vidéo POV)

6. Ajuster le fond de couleur pour qu'il soit de la même durée que le texte.
- Cliquer et glisser sur les extrémités du clip pour le ralonger ou raccourcir

<img alt="21" src="https://github.com/user-attachments/assets/5abd82ea-1f36-46ba-aa24-8b6eeee369ee" />


## Ajuster la taille du fond de couleur pour concorder avec le texte

1. Sélectionner le clip du fond de couleur.
2. Ajouter le filtre « Crop : rectangle ».
<img alt="image" src="https://github.com/user-attachments/assets/1a5d12f5-e271-49cf-ab36-a200becc5e2c" />

3. **IMPORTANT :** Appuyer sur **"Transparent"** pour voir le clip POV en dessous
<img alt="image" src="https://github.com/user-attachments/assets/d5fe9dc0-5d62-40c7-8782-d891df54fa23" />

4. Ajuster les dimensions de l'interface en clickant et glissant les petit carré autour du rectangle

<img alt="image" src="https://github.com/user-attachments/assets/fa4c76fb-0c6f-4d00-a0b1-5dcee23fba60" />



## Ajuster l'opacité de l'interface

1. Sélectionner le clip de l'interface.
2. Ajouter le filtre « Opacité ».
<img alt="image" src="https://github.com/user-attachments/assets/6d16a746-698f-49b5-8429-e372a5f9322d" />


3. Réduire progressivement l'opacité jusqu'à obtenir un résultat satisfaisant.
<img src="https://github.com/user-attachments/assets/29e8c0e8-8275-494a-a514-0704260e9d03" />

## Synchroniser l'apparition du texte

Cette étape permet de donner l'impression que le texte est réellement généré par les interactions avec le keycube.

1. Identifier la première interaction avec le cube.
2. Identifier l'apparition du premier caractère dans l'enregistrement de l'interface.
3. Déplacer le clip de l'interface pour synchroniser ces deux événements.
4. Visionner la séquence.
5. Vérifier la synchronisation des interactions suivantes avec le cube.
6. Découper et ajuster les portions de l'interface au besoin.
7. Réenregistrer l'interface si les écarts sont trop importants.

**Capture d'écran :** Synchronisation des deux pistes vidéo.

# Adaptation aux différents formats

## Format horizontal

- Vérifier que le projet utilise un format 16:9.
- Vérifier le positionnement de l'interface.
- Vérifier la visibilité du keycube.

## Adaptation au format vertical

1. Enregistrer une copie du projet.
2. Modifier le mode vidéo pour utiliser un format 9:16.
3. Ajuster le cadrage de la séquence POV.
4. Redimensionner et repositionner l'interface virtuelle.
5. Vérifier la visibilité des mains et du cube.
6. Vérifier la lisibilité du texte.

# Exportation de la vidéo

## Configurer l'exportation

1. Ouvrir le panneau « Exporter ».
2. Sélectionner un préréglage H.264.
3. Vérifier les paramètres d'exportation.

| Paramètre | Valeur recommandée |
| --- | --- |
| Format | MP4 |
| Codec vidéo | H.264 |
| Résolution horizontale | 1920 × 1080 |
| Résolution verticale | 1080 × 1920 |
| Fréquence d'images | 24 fps |
| Codec audio | AAC |

## Exporter le fichier

1. Ouvrir la page d'export : View -> Export
<img alt="image" src="https://github.com/user-attachments/assets/2ca584a4-4354-47fd-b79f-4d720e61d8a1" />

2. Cliquer sur "Export Video/Audio"
<img alt="image" src="https://github.com/user-attachments/assets/cb539a15-d203-4ce4-864e-61bfef494166" />

3. Choisir l'emplacement de la sauvegarde, le nom du fichier et ensuite "Save".
<img alt="image" src="https://github.com/user-attachments/assets/e0b64018-23d1-4646-b875-d370dfa37fe4" />

4. Un crochet vert sera affiché lorsque le téléchargement est terminé
<img alt="image" src="https://github.com/user-attachments/assets/406bf1e4-6eb2-4c40-9548-45693bcf6bee" />

5. Votre vidéo peut être retrouvée dans l'emplacement où vous l'avez sauvegarder.




# Validation du résultat

Avant de considérer la vidéo comme terminée, vérifier les éléments suivants :

- [ ] Les mains et le keycube sont suffisamment visibles.
- [ ] L'interface virtuelle est lisible.
- [ ] Le texte apparaît progressivement.
- [ ] Les interactions sont synchronisées avec l'apparition du texte.
- [ ] Le positionnement de l'interface est crédible.
- [ ] La vidéo exportée ne contient aucune erreur visuelle.

## Synchronisation du texte

La synchronisation entre les interactions physiques et l'apparition du texte nécessite des ajustements manuels.

La préparation du scénario et le contrôle du rythme des interactions permettent de réduire cette difficulté.

# Résultat final
[Exemple de résultat](https://youtu.be/-ATFroTRqM0)
