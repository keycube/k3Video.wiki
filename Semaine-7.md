# Objectifs
Le but cette semaine est de comparer les logiciels OpenShot et Shotcut à Kdenlive. On va tenter de reproduire une interface graphique avec l'apparition de texte sur l'interface comme on a créé dans Kdenlive la semaine dernière.

# Test 1 — Évaluation des possibilités d'OpenShot

**Objectif :** Vérifier si OpenShot permet de reproduire l'interface virtuelle développée précédemment avec Kdenlive.

**Procédure :**

- Installation et découverte de l'interface d'OpenShot.
- Importation de la séquence vidéo POV.
- Exploration de l'éditeur de titres pour créer une interface virtuelle.
- Tentative de création d'un rectangle semi-transparent à l'aide des modèles disponibles.
- Exploration d'une solution alternative utilisant un fichier SVG.

**Observations :**

L'éditeur de titres d'OpenShot offre plusieurs modèles prédéfinis, mais leur personnalisation semble relativement limitée. La création d'un simple rectangle sans éléments graphiques supplémentaires s'est avérée plus complexe que dans Kdenlive.

Le seul moyen de créé un rectangle semi-transparent est en utilisant le menu Texte. Par contre le seule texte permettant de faire un rectangle garde un contour de texte impossible à retirer. 
<img width="1050" height="614" alt="openshot" src="https://github.com/user-attachments/assets/473d7e1d-5b45-4006-b41e-5dd777a8a81e" />
<img width="1278" height="677" alt="openshiot2" src="https://github.com/user-attachments/assets/9f561692-0f26-4b03-ba60-03c3f6d76bee" />

Une solution utilisant un fichier SVG externe a également été envisagée, sans résultat fonctionnel lors de cet essai. Le fichier SVG ne pouvait être importé dans le logiciel.

**Conclusion :**

À la suite de ces premiers essais, OpenShot semble moins adapté que Kdenlive à la création d'interfaces virtuelles personnalisées. Le logiciel demeure intéressant pour du montage vidéo simple, mais ses outils de création graphique présentent certaines contraintes pour les besoins spécifiques du projet keycube.

Le test a donc été interrompu afin de privilégier des solutions plus adaptées.