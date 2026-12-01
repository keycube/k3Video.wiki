# Tutoriel — Création d'une vidéo POV du keycube avec Shotcut

# Objectif du tutoriel

Ce tutoriel présente les différentes étapes nécessaires à la création d'une vidéo POV (Point of View) du keycube, intégrant une interface virtuelle sur laquelle du texte apparaît progressivement en fonction des interactions de l'utilisateur avec le cube.

L'objectif est de proposer une méthode reproductible, accessible à une personne débutante en production vidéo et utilisant le logiciel open source Shotcut.

# Matériel et logiciels nécessaires

## Matériel

- Un keycube ou un prototype.
- Une caméra GoPro HERO12 ou une caméra équivalente.
- Une carte mémoire.
- Un support de caméra d'action permettant une prise de vue POV.
  - Vous pouvez voir les accessoires que nous recommandons en haut de page ici [[Paramètres Gopro HERO12][
- Un ordinateur.

## Logiciels

- Shotcut : logiciel de montage vidéo. [Lien pour le télécharger](https://www.shotcut.org/)
- L'interface web développée dans le cadre du projet keycube Vidéo.

# Préproduction

## Définir le contenu de la vidéo

Avant de commencer le tournage, déterminer :

- La durée approximative.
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

- Si vous voulez utiliser votre vidéo aux deux formats, utilisez le mode de vue le plus large de votre caméra. (Hyperview pour la Gopro HER012)

## Préparer l'environnement de tournage

1. Choisir un environnement adapté au contenu de la vidéo.
2. S'assurer que l'éclairage est suffisant.
3. Préparer le keycube et les accessoires nécessaires.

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

1. Fixer la caméra sur le support POV.
2. Ajuster son orientation.
3. Placer les mains et le keycube devant la caméra.

**Capture d'écran :** Positionnement de la caméra.

## Vérifier le cadrage

1. Enregistrer une courte séquence de test.
2. Visionner la séquence.
3. Vérifier la visibilité des mains et du keycube.
4. Vérifier l'espace disponible pour l'interface virtuelle.
5. Ajuster l'angle de la caméra si nécessaire.

**Capture d'écran :** Exemple d'un cadrage adéquat.

## Enregistrer la séquence finale

1. Démarrer l'enregistrement.
2. Attendre quelques secondes avant de commencer les interactions.
3. Manipuler le keycube en suivant le scénario prévu.
4. Effectuer les mouvements de manière naturelle.
5. Limiter les mouvements brusques si possible
6. Attendre quelques secondes avant d'arrêter l'enregistrement.
7. Répéter la prise au besoin.

# Création de l'interface virtuelle

## Accéder à l'interface web

1. Accéder à l'interface web de création de texte disponible sur [site du keycube](https://keycube.org/)

**OU**

2. Accéder au dépôt du projet. [Dépôt keycube](https://github.com/keycube/k3Video)
<img alt="image" src="https://github.com/user-attachments/assets/8e98506e-47ae-4385-a425-67c3712bc03e" />

2.1 Télécharger le dossier "Interface Web".
<img src="https://github.com/user-attachments/assets/35d4d9f2-416c-4e32-8621-85a518b73780" />

2.2 Ouvrir le fichier `index.html` dans un navigateur web.


## Configurer l'interface

1. Saisir le texte à afficher.
<img alt="4" src="https://github.com/user-attachments/assets/c1ce2da5-aab0-4900-b36b-dc3c10ddad4f" />
2. Configurer les paramètres d'apparence désirés.
<img alt="5" src="https://github.com/user-attachments/assets/64539af1-0d08-4d79-837b-178a230f29e9" />

3. Configurer le mode d'apparition du texte.
- Vitesse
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
  - Cette page s'ouvre automatiquement
<img alt="image" src="https://github.com/user-attachments/assets/46c630af-c152-46d3-aa75-a99a179f432a" />

2. Sélectionner l'endroit où vous voulez sauvegarder votre projet.
<img alt="image" src="https://github.com/user-attachments/assets/a1adf002-f812-43f0-9a0f-e5e3fcb5c0e5" />

3. Donner un nom au projet.
<img alt="image" src="https://github.com/user-attachments/assets/38b44e5c-88f7-430d-a600-cc9e9e13123c" />

4. Sélectionner le mode vidéo correspondant au format souhaité.
<img alt="image" src="https://github.com/user-attachments/assets/11447dda-8a4f-42d2-aa99-0037ef97b20d" />

5. Créer le projet en appuyant sur "Start".
<img alt="image" src="https://github.com/user-attachments/assets/fcaff66e-3c5e-4758-9d41-040f8e329359" />

**Capture d'écran :** Création d'un nouveau projet.

## Importer les fichiers

1. Sélectionne "Playlist"
<img alt="2" src="https://github.com/user-attachments/assets/ec03e42a-6f5c-4f25-b6aa-34d68530cda4" />

2. Drag and drop le fichier contenant vos séquences.
<img alt="1" src="https://github.com/user-attachments/assets/16e6fbc2-3ff7-4d8c-a18f-d6e9d326d3aa" />

3. Glissez la séquence que vous voulez dans la timeline. (cela crée automatiquement la timeline)
<img alt="3" src="https://github.com/user-attachments/assets/1c9e8df1-a49a-4d24-ab86-f2189fc2a6dd" />

## Créer une nouvelle piste vidéo

3. Ajouter une deuxième piste vidéo au-dessus de V1.
- Clic droit sur V1
<img alt="image" src="https://github.com/user-attachments/assets/98ed8d7b-1847-4acf-be99-91528d5dd0cb" />

- La piste V2 est créée

<img alt="image" src="https://github.com/user-attachments/assets/850e8650-937c-49e7-8898-8e49ed0be72d" />

4. Placer l'enregistrement de l'interface virtuelle sur la piste V2.
<img alt="8" src="https://github.com/user-attachments/assets/0c19f1b7-bdc7-435b-8513-70aa833a761c" />


**La piste V2 permet de superposer l'interface virtuelle à la séquence POV.**



**## Découper la séquence POV À revoir**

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


5. Ajuster la tolérance du filtre.
Augmenter ou diminuer la valeur de "Distance" permet de retirer le fond de couleur
<img alt="14" src="https://github.com/user-attachments/assets/daed1bcd-7141-4440-b971-b8d4db25308c" />
<img alt="13" src="https://github.com/user-attachments/assets/412b0212-4083-409d-bc8c-601abe386f86" />


6. Vérifier qu'il ne reste aucun contour de couleur sur les lettres.
<img alt="15" src="https://github.com/user-attachments/assets/0909c9fe-ba16-4b0b-bdcb-e0859e62a939" />
<img alt="16" src="https://github.com/user-attachments/assets/8a3d05c3-7db5-4bd5-b181-905968a8b251" />

## Ajouter l'écran de l'interface

## Ajuster la taille et la position de l'interface

1. Sélectionner le clip de l'interface virtuelle.
2. Ajouter le filtre « Taille, position et rotation ».
3. Ajuster les dimensions de l'interface.
4. Déplacer l'interface à l'endroit souhaité.
5. Vérifier qu'elle ne bloque pas inutilement les mains ou le keycube.
6. Ajuster sa rotation si nécessaire.

**Capture d'écran :** Positionnement de l'interface virtuelle.

## Ajuster l'opacité de l'interface

1. Sélectionner le clip de l'interface.
2. Ajouter le filtre « Opacité ».
3. Réduire progressivement l'opacité.
4. Trouver un équilibre entre la lisibilité du texte et la visibilité de l'environnement.

**Capture d'écran :** Comparaison avant et après l'ajustement.

## Synchroniser l'apparition du texte

Cette étape permet de donner l'impression que le texte est réellement généré par les interactions avec le keycube.

1. Identifier la première interaction avec le cube.
2. Identifier l'apparition du premier caractère dans l'enregistrement de l'interface.
3. Déplacer le clip de l'interface pour synchroniser ces deux événements.
4. Visionner la séquence.
5. Vérifier la synchronisation des interactions suivantes.
6. Découper et ajuster les portions de l'interface au besoin.
7. Réenregistrer l'interface si les écarts sont trop importants.

**Capture d'écran :** Synchronisation des deux pistes vidéo.

## Ajuster les mouvements de l'interface (facultatif)

Pour améliorer l'intégration visuelle de l'interface, il est possible d'ajuster manuellement sa position au cours de la vidéo.

1. Sélectionner le filtre « Taille, position et rotation ».
2. Activer les images clés (keyframes).
3. Positionner la tête de lecture au début de la séquence.
4. Définir la position initiale de l'interface.
5. Avancer dans la timeline.
6. Ajuster la position de l'interface.
7. Répéter l'opération lorsque nécessaire.

Cette méthode est principalement adaptée aux mouvements simples.

## Ajuster les couleurs de la vidéo

1. Sélectionner la séquence POV.
2. Ajouter les filtres de correction colorimétrique nécessaires.
3. Ajuster la luminosité.
4. Ajuster le contraste.
5. Ajuster la saturation.
6. Vérifier que le résultat demeure naturel.

## Ajuster l'audio

1. Écouter l'audio original de la séquence POV.
2. Ajuster son volume.
3. Retirer les bruits indésirables lorsque possible.
4. Ajouter une piste audio supplémentaire au besoin.
5. Importer une musique ou des effets sonores si nécessaire.
6. Vérifier l'équilibre entre les différentes sources audio.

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

**Capture d'écran :** Comparaison des versions horizontale et verticale.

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

1. Cliquer sur « Exporter le fichier ».
2. Choisir le dossier de destination.
3. Donner un nom au fichier.
4. Attendre la fin de l'exportation.
5. Visionner la vidéo exportée.

# Validation du résultat

Avant de considérer la vidéo comme terminée, vérifier les éléments suivants :

- [ ] Les mains et le keycube sont suffisamment visibles.
- [ ] L'interface virtuelle est lisible.
- [ ] Le texte apparaît progressivement.
- [ ] Les interactions sont synchronisées avec l'apparition du texte.
- [ ] Le positionnement de l'interface est crédible.
- [ ] Les couleurs sont adéquates.
- [ ] Le niveau audio est adéquat.
- [ ] Le format de la vidéo correspond à son utilisation.
- [ ] La vidéo exportée ne contient aucune erreur visuelle.

# Limites de la méthode

## Superposition des mains et de l'interface

L'interface virtuelle étant placée sur une piste supérieure, elle apparaît devant les mains et le keycube lorsque ceux-ci traversent sa zone d'affichage.

Des techniques de masquage peuvent être utilisées pour tenter de résoudre ce problème. Cependant, leur application manuelle peut nécessiter un temps de travail important.

Il est donc recommandé d'anticiper le positionnement de l'interface dès le tournage.

## Suivi des mouvements de caméra

Les mouvements importants et les rotations de la caméra rendent le suivi automatique de l'interface difficile.

L'utilisation d'images clés peut améliorer le résultat, mais ne permet pas nécessairement de reproduire parfaitement une interface ancrée dans un environnement tridimensionnel.

## Synchronisation du texte

La synchronisation entre les interactions physiques et l'apparition du texte nécessite des ajustements manuels.

La préparation du scénario et le contrôle du rythme des interactions permettent de réduire cette difficulté.

# Résultat final

Insérer un exemple de vidéo réalisée en suivant les étapes de ce tutoriel.

Présenter également, si possible, une comparaison entre la séquence POV originale et le résultat final intégrant l'interface virtuelle.
