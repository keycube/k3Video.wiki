# Créer une vidéo POV du keycube avec interface virtuelle
 
## Objectif
 
Ce tutoriel présente les étapes nécessaires à la création d'une vidéo en vue à la première personne (POV) du keycube. Une interface virtuelle y est intégrée, sur laquelle du texte apparaît progressivement selon les interactions de la personne utilisatrice avec l'appareil.
 
La méthode se veut reproductible et accessible à une personne débutante en production vidéo. Le montage se fait avec le logiciel _open source_ **Shotcut**.
 
**Voir le résultat attendu :** [exemple de vidéo finale](https://youtu.be/-ATFroTRqM0)
 
## Vue d'ensemble
 
| Étape | Ce que vous faites | Résultat |
| --- | --- | --- |
| 1. Planifier | Choisir le format et écrire le scénario | Un tableau interaction → texte |
| 2. Filmer | Tourner la séquence POV avec la GoPro | Une vidéo des mains et du keycube |
| 3. Créer le texte | Générer le texte animé avec l'interface web | Une vidéo du texte sur fond uni |
| 4. Monter | Superposer et synchroniser dans Shotcut | Un projet Shotcut |
| 5. Exporter | Exporter en MP4 | La vidéo finale |
 
> **Conseil :** enregistrez votre projet Shotcut souvent (**Ctrl + S**, ou **Cmd + S** sur macOS).
 
# 1. Matériel et logiciels
 
## Matériel
 
- Un keycube
- Une caméra GoPro HERO12 ou une caméra équivalente
- Une carte mémoire
- Un ordinateur
- Un support de caméra d'action permettant une prise de vue en première personne :
  - Harnais de corps
  - J-Hook (monture en plastique pour fixer la GoPro au harnais)
  - Vis pour caméra
  - [Exemple d'ensemble complet](https://www.amazon.ca/dp/B0C7ZG3VVY)
 
## Logiciels
 
- **Shotcut** : logiciel de montage vidéo gratuit, compatible macOS, Linux et Windows. [Télécharger Shotcut](https://www.shotcut.org/download/)
- **[L'interface web](https://keycube.github.io/k3Video/InterfaceWeb/)** développée dans le cadre du projet keycube Vidéo
 
# 2. Préproduction
 
## Choisir le format de la vidéo
 
Le format doit être choisi **avant le tournage**, car il détermine le cadrage.
 
| Format | Résolution finale | Utilisation |
| --- | --- | --- |
| Horizontal (16:9) | 1920 × 1080 ou 4k | YouTube, site web, présentation |
| Vertical (9:16) | 1080 × 1920 | Shorts, Reels, TikTok |
 
- Si vous voulez utiliser la vidéo dans les deux formats, choisissez le mode de vue le plus large de votre caméra afin de garder de la marge pour recadrer (voir [[Angles de vue GoPro HERO12]]).
 
## Choisir une fréquence d'images unique
 
Utilisez **la même fréquence d'images partout** : à la caméra, dans le projet Shotcut et à l'exportation. Ce tutoriel utilise **24 fps**.
 
> Si vous mélangez des fréquences (par exemple, 24 fps à la caméra et 30 fps dans Shotcut), le mouvement peut paraître saccadé et la synchronisation devient plus difficile.
 
## Écrire le scénario
 
Avant de tourner, déterminez :
 
- La durée approximative (30-60 secondes)
- Le texte que vous voulez afficher dans l'interface virtuelle.
- Les interactions à effectuer avec le keycube.
- Le format de diffusion souhaité. (Vertical ou horizontal)
 
## Préparer l'environnement de tournage
 
1. Choisir un environnement adapté au contenu de la vidéo :
   - de préférence en extérieur ;
   - bien éclairé.
2. Préparer le keycube et les accessoires nécessaires (batterie de la caméra chargée, carte mémoire vide).
 
# 3. Tournage de la vidéo POV
 
## Configurer la caméra
 
Configurer la GoPro HERO12 selon les paramètres suivants :
 
| Paramètre | Valeur recommandée |
| --- | --- |
| Résolution | 4K |
| Fréquence d'images | 24 fps |
| Objectif numérique | HyperView (voir la remarque ci-dessous) |
| Stabilisation | Activée |
| Orientation | Selon le format choisi |
 
> **Remarque :** HyperView est un mode 16:9 très large qui étire les bords de l'image. Si vous prévoyez aussi une version verticale, le format 8:7 (capteur complet) laisse plus de marge pour recadrer. Consultez la page [[Angles de vue GoPro HERO12]] pour comparer.
 
## Installer la caméra
 
1. Fixer la caméra sur le harnais de corps.
2. Ajuster son orientation.
3. Placer les mains et le keycube devant la caméra.
 
<img alt="Caméra installée sur le harnais" src="https://github.com/user-attachments/assets/066029ef-595a-4d09-b058-8effc6ce5984" />
 
## Vérifier le cadrage
 
1. Enregistrer une courte séquence de test.
2. Visionner la séquence.
3. Vérifier que les mains et le keycube sont bien visibles.
4. Vérifier qu'il reste de l'espace pour l'interface virtuelle.
5. Ajuster l'angle de la caméra si nécessaire.
 
**Exemple de cadrage adéquat :**
 
- le keycube est bien visible ;
- il reste assez d'espace au-dessus du keycube pour afficher l'interface et le texte.
 
<img alt="Exemple de cadrage adéquat" src="https://github.com/user-attachments/assets/defafc28-c521-4595-8c90-e896d6a13875" />
 
## Enregistrer la séquence finale
 
1. Démarrer l'enregistrement.
2. Attendre quelques secondes avant de commencer les interactions.
3. Manipuler le keycube en suivant le scénario.
4. Effectuer les mouvements naturellement, en évitant les gestes brusques.
5. Attendre quelques secondes avant d'arrêter l'enregistrement.
6. Refaire la prise au besoin.
 
> **Astuce :** en visionnant la prise retenue, notez combien de temps dure la saisie du texte. Cette durée vous servira à régler la vitesse d'apparition des lettres à l'étape suivante.
 
# 4. Création du texte animé
 
## Ouvrir l'interface web
 
**Option A :** ouvrir directement l'[interface web en ligne](https://keycube.github.io/k3Video/InterfaceWeb/).
 
**Option B :** utiliser une copie locale.
 
1. Accéder au [dépôt du projet keycube](https://github.com/keycube/k3Video) (_open source_).
 
<img alt="Dépôt GitHub du projet" src="https://github.com/user-attachments/assets/8e98506e-47ae-4385-a425-67c3712bc03e" />
 
2. Télécharger le dossier « Interface Web ».
 
<img alt="Téléchargement du dossier Interface Web" src="https://github.com/user-attachments/assets/35d4d9f2-416c-4e32-8621-85a518b73780" />
 
3. Ouvrir le fichier `index.html` dans un navigateur web.
 
## Configurer l'interface
 
1. Saisir le texte à afficher.
 
<img alt="Saisie du texte" src="https://github.com/user-attachments/assets/c1ce2da5-aab0-4900-b36b-dc3c10ddad4f" />
 
2. Configurer l'apparence :
   - vitesse d'apparition des lettres (à régler selon la durée notée au tournage) ;
   - police, couleur et taille du texte ;
   - couleur de fond (choisissez une couleur absente du texte, car elle sera retirée au montage) ;
   - curseur ;
   - délai avant l'apparition du texte (donne de la souplesse au montage) ;
   - délai après l'apparition du texte.
 
<img alt="Paramètres d'apparence" src="https://github.com/user-attachments/assets/64539af1-0d08-4d79-837b-178a230f29e9" />
 
3. Tester le rendu : appuyer sur **« Type-it »** pour voir comment le texte apparaîtra.
 
## Enregistrer et télécharger
 
1. Sélectionner **« Record video »**, puis **« Type-it »** pour enregistrer l'animation.
 
<img alt="Enregistrement de l'interface" src="https://github.com/user-attachments/assets/0ddd1272-f658-4fc9-8a67-45fa120f3dbf" />
 
2. Télécharger la vidéo.
 
<img alt="Téléchargement de la vidéo" src="https://github.com/user-attachments/assets/ddcfa161-0848-4b63-beb7-abaae3657e99" />
 
# 5. Organisation des fichiers
 
1. Transférer la séquence POV de la caméra vers l'ordinateur.
2. Récupérer l'enregistrement de l'interface virtuelle.
3. Ranger les fichiers dans une structure de dossiers claire :
 
```
keycube-video/
├── Sources/
│   ├── POV/
│   └── Interface/
├── Projet/
└── Exports/
```
 
# 6. Montage dans Shotcut
 
## Structure finale de la timeline
 
Voici l'organisation que vous allez construire. Gardez-la en tête pendant toute cette section :
 
| Piste | Contenu |
| --- | --- |
| **V3** | Texte de l'interface (vidéo générée à l'étape 4) |
| **V2** | Fond de couleur de l'interface |
| **V1** | Séquence POV |
 
Dans Shotcut, une piste placée plus haut s'affiche **par-dessus** les pistes inférieures.
 
## 6.1 Créer le projet
 
1. Ouvrir Shotcut. La page d'accueil s'ouvre automatiquement.
 
<img alt="Page d'accueil de Shotcut" src="https://github.com/user-attachments/assets/46c630af-c152-46d3-aa75-a99a179f432a" />
 
2. Choisir l'emplacement du projet (le dossier `Projet/`).
 
<img alt="Choix de l'emplacement" src="https://github.com/user-attachments/assets/a1adf002-f812-43f0-9a0f-e5e3fcb5c0e5" />
 
3. Donner un nom au projet.
 
<img alt="Nom du projet" src="https://github.com/user-attachments/assets/38b44e5c-88f7-430d-a600-cc9e9e13123c" />
 
4. Sélectionner le mode vidéo :
   - **HD 1080p 24 fps** : format horizontal en HD (recommandé) ;
   - **4K UHD 2160p 24 fps** : format horizontal en 4K ;
   - **format vertical** : Shotcut propose **Social media → Vertical HD 30 fps**. Pour rester à 24 fps, créez plutôt un mode personnalisé de 1080 × 1920 à 24 fps (**Paramètres → Mode vidéo → Personnalisé → Ajouter**).
 
<img alt="image" src="https://github.com/user-attachments/assets/2388bad9-01ed-4e9e-993b-39dd84820f27" />
 
5. Créer le projet en appuyant sur **« Start »**.
 
<img alt="image" src="https://github.com/user-attachments/assets/32940564-6e6c-4d71-9cae-4a1058edea2a" />
 
## 6.2 Importer les fichiers
 
1. Ouvrir le panneau **« Playlist »**.
 
<img src="https://github.com/user-attachments/assets/ba06fbbc-ce05-4068-b203-fdd69d30123b" />
 
2. Glisser la séquence POV et la vidéo de l'interface dans la **Playlist**.
 
<img alt="Fichiers dans la Playlist" src="https://github.com/user-attachments/assets/72778e70-3975-4a05-acb5-69de7c8205d6" />
 
3. Glisser la séquence POV dans la timeline. Cela crée automatiquement la piste **V1**.
 
<img alt="55" src="https://github.com/user-attachments/assets/1aef5b2e-eadc-4d68-81eb-fef19a1ed942" />

 
## 6.3 Découper la séquence POV
 
Faites cette étape **avant** d'ajouter les autres pistes, pour ne pas décaler ce qui sera superposé.
 
1. Placer la tête de lecture au début de la portion à conserver.
2. Diviser le clip avec le raccourci **S**.
3. Sélectionner la portion inutile et la supprimer.
4. Répéter l'opération à la fin de la séquence.
5. Retirer d'autres portions inutiles au besoin.
 
> Si la vidéo POV contient du son que vous ne voulez pas garder, cliquez sur l'icône de haut-parleur de la piste pour la rendre muette.
 
## 6.4 Ajouter les pistes V2 et V3
 
1. Faire un clic droit sur l'en-tête de la piste V1 et choisir l'ajout d'une piste vidéo.
 
<img alt="56" src="https://github.com/user-attachments/assets/89cff239-3c0f-414a-80c0-483577fb6fcb" />
 
2. La piste V2 est créée.
V2 reste vide pour le moment : elle accueillera le fond de couleur à l'étape 6.7.

3. Répéter l'opération pour créer la piste **V3**.
<img alt="57 (3 tracks)" src="https://github.com/user-attachments/assets/95c6aabd-a152-4972-bde2-01ccfb5fb9fc" />

 
## 6.5 Placer le texte de l'interface
 
1. Glisser la vidéo de l'interface depuis la Playlist vers la piste **V3**.
 
<img alt="58" src="https://github.com/user-attachments/assets/5bff79c6-9829-4fbe-a5f2-af99b6bf560f" />
 
## 6.6 Retirer l'arrière-plan du texte
 
1. Sélectionner le clip de l'interface sur la piste V3.
2. Ouvrir le panneau **Filtres**.
 
<img alt="59" src="https://github.com/user-attachments/assets/9711f139-fa79-4928-b823-e0465720b50d" />

3. Ajouter le filtre **« Chroma Key: Simple »**.
 - Appuyer sur l'icône **« + »**
 - Taper **« Chroma key »** dans la barre de recherche
 
<img alt="61" src="https://github.com/user-attachments/assets/a65c685f-ba91-4cba-8fe5-5ffd2e39d037" />
<img alt="62" src="https://github.com/user-attachments/assets/0d08650e-2a0f-4bfe-9a10-bd7dbf2b9555" />

4. Sélectionner la couleur d'arrière-plan à retirer :
   - cliquer sur la pipette ;
   - cliquer sur le fond de couleur dans l'aperçu.
 
<img alt="63" src="https://github.com/user-attachments/assets/c68f3dd3-5558-4ddc-83b3-88306dd93cd3" />
 
5. Ajuster la valeur **« Distance »** jusqu'à ce que le fond disparaisse tout en gardant le texte lisible. Une valeur d'**environ 65 %** donne généralement un bon résultat.

<img alt="64" src="https://github.com/user-attachments/assets/e2c6af20-b2a4-4b22-b633-b7784576c989" />
 
6. Vérifier qu'il ne reste aucun contour coloré autour des lettres.
 
<img alt="Vérification des contours" src="https://github.com/user-attachments/assets/0909c9fe-ba16-4b0b-bdcb-e0859e62a939" />
<img alt="Texte sans contour" src="https://github.com/user-attachments/assets/8a3d05c3-7db5-4bd5-b181-905968a8b251" />

## 6.7 Déplacer et ajuster le texte (Falcultatif)

1. Ajouter le filtre «Size, Position & Rotate»
<img alt="position1" src="https://github.com/user-attachments/assets/014dbed3-e323-4a98-9b28-95821ece6a07" />

2. Déplacer le texte grâce à la boule au centre de la vidéo
3. Ajuster la taille du texte avec les 4 coins de la vidéo

<img alt="size111" src="https://github.com/user-attachments/assets/82b27421-e038-49f2-a4f9-31d9834aa3da" />

 
## 6.9 Synchroniser le texte avec les interactions
 
Cette étape donne l'impression que le texte est réellement produit par les interactions avec le keycube.
 
1. Repérer, sur V1, la première interaction avec le keycube.
2. Repérer, sur V3, l'apparition du premier caractère.
3. Déplacer le clip de V3 pour faire coïncider ces deux moments.
4. Visionner la séquence.
5. Vérifier la synchronisation des interactions suivantes, en vous aidant de votre tableau de scénario.
6. Au besoin, découper le clip du texte (raccourci **S**) et décaler les morceaux.
7. Si les écarts restent trop importants, réenregistrer l'interface avec une vitesse d'apparition différente.
 
## 6.1.1 Créer le fond de l'interface
 
### Ajouter le fond de couleur
 
1. Cliquer sur l'en-tête de la piste **V2** pour la sélectionner.
2. Ouvrir **File → New → Color **
 
<img alt="65" src="https://github.com/user-attachments/assets/88d001a1-ac4b-4c96-997f-040f57178615" />
 
4. Sélectionner la couleur de l'interface.
 
<img alt="66" src="https://github.com/user-attachments/assets/6d85f9ed-d3b0-4e62-b88c-e2ba7f2e26c7" />
 
5. Cliquer sur **« Add to timeline »**. Si le clip arrive sur une autre piste, le glisser sur **V2**.
 
<img alt="67" src="https://github.com/user-attachments/assets/2d8f1f02-1334-4eb0-8e38-0778fdb36719" />

6. Ajuster la durée du fond pour qu'elle corresponde à celle du texte : cliquer sur une extrémité du clip et la glisser pour l'allonger ou le raccourcir.
 
<img alt="68" src="https://github.com/user-attachments/assets/b47e9dd2-296f-4342-9304-8133a22c85d5" />
 
### Redimensionner le fond
 
1. Sélectionner le clip du fond de couleur (V2).
2. Ajouter le filtre **« Crop: Rectangle »**.

<img alt="69" src="https://github.com/user-attachments/assets/ee4cdb50-07a1-4553-97bd-42962564a8ff" />
 
3. **Important :** cliquer sur **« Transparent »** pour voir la séquence POV en dessous.
4. Ajuster les dimensions en cliquant et en glissant les petits carrés autour du rectangle, de façon à encadrer le texte.
<img alt="71 transparent 2" src="https://github.com/user-attachments/assets/bf1b460a-02ad-4704-8215-38ac6dfe0b33" />
 
### Rendre le fond semi-transparent
 
1. Sélectionner le clip du **fond de couleur (V2)**. N'appliquez pas ce filtre au texte, sinon il deviendra transparent lui aussi.
2. Ajouter le filtre **« Opacity »**.

<img alt="fond semi transparent" src="https://github.com/user-attachments/assets/d0f5f985-d339-4559-95ca-c1962774c621" />

 
3. Réduire progressivement l'opacité jusqu'à obtenir un résultat satisfaisant.
 
<img alt="73" src="https://github.com/user-attachments/assets/e6c1526c-7de6-4a9e-b6c4-c66bbaa70000" />
 
## 6.1.2 Visionner et vérifier
 
1. Visionner toute la séquence.
2. Vérifier que le texte reste lisible, que le fond encadre bien le texte et que la synchronisation est juste.
3. Enregistrer le projet (**Ctrl + S**).
 
# 7. Version verticale (facultatif)
 
À faire seulement si vous voulez une seconde version au format 9:16.
 
1. Enregistrer une copie du projet (**File → Save As**) sous un autre nom.
2. Changer le mode vidéo pour un format 1080 × 1920 à 24 fps (**Paramètres → Mode vidéo**).
3. Recadrer la séquence POV pour garder les mains et le keycube au centre.
4. Redimensionner et repositionner le texte (V3) et le fond (V2).
5. Vérifier la visibilité des mains et du keycube.
6. Vérifier la lisibilité du texte.
 
# 8. Exportation
 
1. Ouvrir le panneau d'exportation : **View → Export** (en haut à gauche de l'interface du logiciel).
 
<img alt="image" src="https://github.com/user-attachments/assets/192e342a-e918-4190-a183-87d3d348d666" />
 
2. Choisir un préréglage **H.264 High Profile** et vérifier les paramètres (advanced) :
<img alt="export1" src="https://github.com/user-attachments/assets/c6b1c9f1-63e7-427d-9ab1-4346d5f9aceb" />

## Réglages avancés de l'exportation (Advanced)

> Seules la **résolution**, le **ratio** et la **qualité** changent selon l'usage. Tout le reste reste identique.

### Onglet Video

| Réglage | Valeur à choisir |
| --- | --- |
| Reframe | Ne pas utiliser |
| Resolution | **1920 × 1080** (horizontal) · **1080 × 1920** (vertical) · 3840 × 2160 (4K) |
| Aspect ratio | **16 : 9** (horizontal) · **9 : 16** (vertical) |
| Frames/sec | **24** (identique au projet) |
| Color range | **Broadcast Limited (MPEG)** (le plus compatible avec les lecteurs et le web) |
| Scan mode | Progressive |
| Field order / Deinterlacer | Ne pas toucher (sert seulement aux vidéos entrelacées) |
| Interpolation | Bilinear, ou **Bicubic** pour réduire du 4K vers le 1080p (plus net) |
| Use preview scaling | Décoché |
| Parallel processing | Décoché (à cocher seulement pour accélérer un brouillon) |

### Onglet Codec

| Réglage | Valeur à choisir |
| --- | --- |
| Codec | **libx264** (H.264) |
| Rate control | **Quality-based VBR** |
| Quality | **60–70 %** (web, réseaux sociaux) · 70–80 % (présentation) · 50 % (brouillon) |
| GOP / B frames | Laisser les valeurs par défaut |
| Codec threads | 0 (automatique) |
| Use hardware decoder | Décoché |
| Disable video | Décoché |

### Onglet Audio

| Réglage | Valeur à choisir |
| --- | --- |
| Channels | 2 (stereo) |
| Sample rate | 48000 Hz |
| Codec | aac |
| Rate control | Average Bitrate |
| Bitrate | 192k ou 256k |
| Disable audio | **Coché** si la vidéo n'a pas de son utile |
<img alt="Export 2" src="https://github.com/user-attachments/assets/561b31d6-6923-40eb-984d-b4baa4daf15e" />

 
3. Sélectionner from **«Timeline»** et Cliquer sur **« Export Video/Audio »**.
 
<img alt="Bouton Export Video/Audio" src="https://github.com/user-attachments/assets/cb539a15-d203-4ce4-864e-61bfef494166" />
 
4. Choisir l'emplacement (le dossier `Exports/`) et le nom du fichier, puis cliquer sur **« Save »**.
 
<img  alt="export4" src="https://github.com/user-attachments/assets/74aaf835-4dd7-464a-b7a3-fac9d9865b1e" />

5. Un crochet vert s'affiche lorsque l'exportation est terminée.
 
<img alt="Exportation terminée" src="https://github.com/user-attachments/assets/406bf1e4-6eb2-4c40-9548-45693bcf6bee" />
 
La vidéo se trouve dans le dossier où vous l'avez enregistrée.
 
# 9. Liste de vérification finale
 
Avant de considérer la vidéo comme terminée, vérifier les éléments suivants :
 
- [ ] Les mains et le keycube sont suffisamment visibles.
- [ ] L'interface virtuelle est lisible.
- [ ] Le texte apparaît progressivement.
- [ ] Les interactions sont synchronisées avec l'apparition du texte.
- [ ] Le positionnement de l'interface est crédible.
- [ ] La vidéo exportée ne contient aucune erreur visuelle.
 
# 10. Dépannage et conseils
 
| Problème | Solution |
| --- | --- |
| Un contour coloré reste autour des lettres | Augmenter un peu la valeur « Distance » du filtre Chroma Key. |
| Les lettres deviennent transparentes ou incomplètes | Réduire la valeur « Distance », ou choisir dans l'interface web une couleur de fond plus éloignée de celle du texte. |
| Le texte se décale de plus en plus par rapport aux gestes | Découper le clip du texte et recaler chaque morceau, ou réenregistrer l'interface avec une autre vitesse. |
| Le texte est difficile à lire | Augmenter l'opacité du fond ou la taille du texte. |
| La vidéo paraît saccadée | Vérifier que la caméra, le projet et l'exportation utilisent la même fréquence d'images. |
| Le keycube sort du cadre en version verticale | Recadrer la séquence POV ou refilmer avec un mode de vue plus large. |
 
**À retenir :** la synchronisation demande toujours quelques ajustements manuels. Un scénario précis et un rythme de saisie régulier pendant le tournage réduisent beaucoup ce travail.
 
# Annexe : 

## Raccourcis Shotcut utiles
 
| Action | Raccourci |
| --- | --- |
| Diviser le clip à la tête de lecture | **S** |
| Ouvrir une autre source (couleur, texte…) | **Ctrl + Shift + O** |
| Enregistrer le projet | **Ctrl + S** |
| Lecture / pause | **Barre d'espace** |
| Avancer / reculer d'une image | **→ / ←** |
 
Sur macOS, remplacer **Ctrl** par **Cmd**.

## Tutoriel vidéo (Anglais)

Voici le lien pour écouter la version vidéo du tutoriel : [keycube video tutorial](https://youtu.be/TohQzX_qUwQ)
 