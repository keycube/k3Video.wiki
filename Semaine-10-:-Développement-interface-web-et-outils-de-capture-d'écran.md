# Objectifs de la semaine

- Développer une interface web permettant d'afficher graduellemement du texte comme si il était tappé avec le keycube. 
- Déterminer l'outil d'enregistrement d'écran idéal pour capturer l'interface web.

# Objectif 1 : Créer l'interface web

**Contraintes :** L'intelligence artificielle sera utilisé pour le développement de l'interface web pour accélérer la progression du projet et s'assurer d'avoir les outils nécessaire à la création d'une vidéo POV dans les délais du projet.

## Fonctionnalités attendues de l'interface

- **Texte personnalisable** : On écrit à l'avance exactement ce que l'on veut afficher.
- **Animation de frappe** : les caractères apparaissent un par un.
- **Vitesse ajustable** : la vitesse d'apparition des caractères est ajustable.
- **Curseur clignotant** : pour reproduire l'apparence d'un véritable terminal.
- **Fond personnalisable** : par exemple un fond vert pour faciliter l'incrustation dans tes vidéos POV.
- **Mode plein écran** : pour enregistrer l'interface sans les boutons de configuration.

## Première itération de l'interface
<img alt="image" src="https://github.com/user-attachments/assets/a6581104-64f3-476b-8160-9abf851cfc25" />

**Mode capture**
<img alt="image" src="https://github.com/user-attachments/assets/76d4472c-294f-426e-a9e6-09ed9c411ea0" />

### Observations
Cette première itération permet de : 
- Choisir le texte qu'on veut afficher.
- Chosir entre un fond vert ou bleu pour faciliter le Chroma Key.
- Choisir la vitesse de frappe.

À améliorer : 
- Augmenter la taille du texte
- Ajouter différents modes pour vidéo verticale et horizontale.

## Deuxième itération de l'interface

### Modifications apportées
- Changement de la police 
- Option de grossir la taille de police
- Format d'affichage vertical et horizontal pour faciliter la création des deux types de vidéos

**Vertical**
<img alt="image" src="https://github.com/user-attachments/assets/820546ea-3df0-45c2-a8a1-f9b10b7d4ec6" />

**Horizontal**
<img alt="image" src="https://github.com/user-attachments/assets/ca749d42-e2ff-4354-b138-0be5959154aa" />

### Problèmes rencontrés

- Mauvais alignement des mots en mode vertical en augmentant la taille du texte

**Taille 46 px**
<img alt="image" src="https://github.com/user-attachments/assets/e4943158-d9c5-44a3-b362-3dd9dbebbe9a" />

**Taille 86 px**
<img alt="image" src="https://github.com/user-attachments/assets/a26d0769-d20e-4ed4-bd05-63a813385cfa" />

- Taille maximale du texte insuffisant en mode horizontal
<img alt="image" src="https://github.com/user-attachments/assets/d6120480-f0df-4dcf-9e0f-7bbe011eab5c" />

### À corriger
- **Alignement du texte :** corriger le positionnement des lignes lorsque la taille de la police augmente, particulièrement en format vertical.
- **Taille maximale du texte :** permettre d'augmenter davantage la taille du texte en format horizontal (4K).
- **Positionnement du curseur :** s'assurer que le curseur reste correctement aligné avec le texte lorsque sa taille change.
- **Prévisualisation :** s'assurer que la taille et la position du texte restent proportionnelles entre la prévisualisation et le mode capture.

# Objectif 2 : Déterminer l'outil d'enregistrement d'écran

L'interface web doit être enregistrée afin de pouvoir importer l'animation de texte dans un logiciel de montage vidéo.

[OBS Studio](https://obsproject.com/) est envisagé comme outil d'enregistrement puisqu'il est open source et permet de configurer la résolution des captures.  

### Tests à effectuer

- Configurer OBS pour enregistrer l'interface en format vertical (1080 × 1920).
- Configurer OBS pour enregistrer l'interface en format horizontal (3840 × 2160).
- Vérifier la qualité du texte dans les enregistrements.
- Importer les captures dans Kdenlive ou Shotcut et tester l'incrustation avec un effet Chroma Key.





