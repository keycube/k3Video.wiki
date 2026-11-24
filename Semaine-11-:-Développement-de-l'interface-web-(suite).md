# Objectif

Cette semaine, l'objectif est de compléter l'interface web. La page web sera construite graduellement et chaque étape sera documenté sur cette page.


# Fonctionnalités de base attendues

- **Texte personnalisable** : On écrit à l'avance exactement ce que l'on veut afficher.
- **Animation de frappe** : les caractères apparaissent un par un.
- **Vitesse ajustable** : la vitesse d'apparition des caractères est ajustable.
- **Curseur clignotant** : pour reproduire l'apparence d'un véritable terminal.
- **Fond personnalisable** : Fond vert ou bleu pour en faciliter le retrait dans le logiciel de montage.
- **enregistrement de l'écran** : Permettre d'enregistrer la partie de l'écran où s'affiche le texte.

# Développement de l'interface

Comparamment à la semaine dernière où j'ai utilisé _**chat GPT**_, je vais utiliser _**Claude**_ pour développer mon interface web.

## Étape 1 : Créer une interface permettant d'entrer du texte et l'afficher. 

**L'interface affiche bien le texte avec l'effet "Typewriter" désiré (Les caractères apparaissent un à un).**
<img alt="image" src="https://github.com/user-attachments/assets/1f5990a8-8eae-4b56-a2b0-2ea0244b0452" />

## Étape 2 : Enregistrement de l'écran

**Deux méthodes d'enregistrement d'écrans ont été considérés**

### navigator.mediaDevices.getDisplayMedia()
- Enregistre la page web en entier.
- Demande de permission avant chaque enregistrement.

On ne peut donc pas enregistrer un endroit précis de la page web, ce qui est essentiel pour faciliter le pipeline de procuction des vidéos POV.

### canvas.captureStream(frameRate)

- Permet d'enregistrer un canva précis
- Vidéo retournée au format .webm ou .mp4

Nous utiliserons cette méthode puisqu'elle nous permettera d'enregistrer la zone précise où le texte est affiché.

#### Résultat : l'enregistrement du canva d'affichage de texte fonctionne

- La output box est maintenant un canva pour pouvoir l'enregistrer.
- On doit cocher l'option "record video" et ensuite cliquer sur "Type it" pour enregistrer la output box.
- un délais de 3 secondes est ajouté avant l'écriture de la première lettre pour s'assurer que l'enregistrement commence avec seulement le curseur et offrir de la souplesse au montage.

<img alt="image" src="https://github.com/user-attachments/assets/afe164c2-151d-44e7-924b-72e81573d063" />

#### Une section pour télécharger la vidéo apparaît une fois la vidéo enregistrée

<img alt="image" src="https://github.com/user-attachments/assets/92956aec-ec55-423b-ab6e-696fb535b24e" />

#### La vidéo est téléchargée correctement en mp4 sur mon ordinateur

<img alt="image" src="https://github.com/user-attachments/assets/a1557583-4eb9-4ca6-a856-f02df05ff995" />


## Étape 3 : Développer deux écrans d'affichage de texte pour les deux format vidéos (Vertical et horizontal)

- Nous avons maintenant deux options de résolution : 1920 x 1080 **(horizontal)** et 1080 x 1920 **(vertical)**

### Horizontal
<img alt="image" src="https://github.com/user-attachments/assets/c2ec4412-563a-49d9-92da-d6cee6c65dd0" />

### Vertical
<img alt="image" src="https://github.com/user-attachments/assets/ff8f0e9e-99c4-4f46-a3e4-aad83734ee2e" />

## Étape 4 : Changer la police de l'interface et options de couleur du texte en output.

- La police à maintenant un aspect plus moderne/fun pour concorder avec l'image de marque de keycube.
- La police utilisée est Inter Tight (police gratuite sur [Google Fonts](https://fonts.google.com/))

<img alt="image" src="https://github.com/user-attachments/assets/625f4350-b655-414d-9ed8-ff6571cc8896" />

- On peux maintenant **choisir la couleur du texte** qui sera affiché sur le fond vert pour offrir une plus grande flexibilité de création aux utilisateurs.

<img alt="image" src="https://github.com/user-attachments/assets/844b8a5d-ba65-4838-a1b2-757e9579c2f9" />

## Étape 5 : Couleur de fond bleu.

- Il était important d'jouter une autre option de couleur de fond. Cela permet aux utilisateurs de facilement retirer leur fond peu importe la couleur du texte.

<img alt="image" src="https://github.com/user-attachments/assets/39385979-9c97-4c41-9e31-251103843855" />

## Options supplémentaires

- La lecture d'un fichier Json provenant du keycube permettant d'avoir le texte exact tappé sur le cube ainsi que son rythme exact tappé par l'utilisateur. Cela permettarait d'avoir une concordance parfaite entre la vidéo et le texte apparaissant dans la vidéo POV.

## Étape 6 : Tester dans le logiciel de montage Shotcut

Procédure : 

- Enregistrer une vidéo sur l'interface web.
- Importer la vidéo dans Shotcut.
- Retirer le fond vert et s'assurer que seul le texte reste visible.

### Test 1 : Horizontal avec fond vert
<img alt="image" src="https://github.com/user-attachments/assets/1941636c-ea7e-4fe3-a14e-698698b7ca54" />

#### Observations 
- Le fond vert est bien retiré
- Les lettres perdent un peu leurs détails en retirant le fond vert (bien observable sur le "W").

**Avant**
<img alt="image" src="https://github.com/user-attachments/assets/f5faecdc-31e2-4712-8106-52bbea9f0509" />

**Après**
<img alt="image" src="https://github.com/user-attachments/assets/8046525b-010d-4ef9-8d27-6e1535b45b9b" />

### Test 2  : Horizontal avec fond bleu

<img alt="image" src="https://github.com/user-attachments/assets/4f468760-e3f6-41b9-9cdc-2864fe5b48a2" />

### Observations
- Le fond bleu est bien retiré
- Les lettres ne semblent perdre aucun détails comparativement au test avec le fond vert.

**Avec fond vert**

<img alt="image" src="https://github.com/user-attachments/assets/d35fd6c2-98e0-42f3-a64e-b25ee77fd5ba" />

**Avec fond bleu**

<img alt="image" src="https://github.com/user-attachments/assets/e8c74782-607c-44a0-9d29-8d7bece0c01f" />

### Recommandations
 Il est recommander d'utiliser le fond bleu lorqu'on veux avoir un texte de couleur blanc. Peut-être qu'on obtiendrait un meilleur résultat avec le fond pour untexte d'une couleur différente.

## Étape 7 : Ajouter l'option varier la taille du texte

- Nous pouvons maintetant ajuster la taille du texte en fonction des préférences de l'utilisateur.
- Permet de voir directement quel sera le résulat visuel final dans le format choisi.

<img alt="image" src="https://github.com/user-attachments/assets/ee0a3c5c-eb53-4be6-b4bc-2fad2cc78669" />
<img alt="image" src="https://github.com/user-attachments/assets/28e62387-253a-43f6-9904-cfd31190e0ce" />



















