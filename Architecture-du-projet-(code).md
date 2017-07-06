# Architecture du projet

Le projet est constitué de deux parties : une partie pour la génération aléatoire de visualisation et une partie visualisation de données pour un jeu de données spécifiques. Ces deux parties suivent une architecture de type MVC : Modèle-vue-contrôleur. 
* La partie vue correspond à tous ce qui est visible par l'utilisateur. 
* Le modèle est en interaction directe avec les données c'est à dire que c'est lui qui ira chercher les données, les modifier, les créer, les supprimer. C'est ainsi que l'on récupérera les données avant de les afficher dans la visualisation des données. 
* Pour finir, le contrôleur est la partie du code qui contiendra toute la logique du projet. Il fera le lien entre le modèle et la vue, interagira sur les données récupérer, ... 

## Partie aléatoire

### Contrôleur

Le contrôleur correspond au fichier : **controller.js**

Ce fichier contient :
- Une fonction qui consiste à générer aléatoirement un chiffre entre 1 et 4 pour récupérer aléatoirement un jeu de données parmi les 4 jeux de données proposées dans la liste "_data Array_" (c'est une solution temporaire, dans la version finale, on utilisera sûrement une autre méthode)
- Une fonction appelant le fichier "_rest.php_" afin de récupérer les données sur le site de l'open data
    - Dans cette même fonction, on récupèrera les métadonnées du jeu de données correspondant
    - Et pour finir, on appellera "_drawrandomvisualization()_" dans le fichier "_draw.js_" afin d'afficher la visualisation sur la page

### Vu

La vu correspond au fichier : **visualisation/index.php**

Ce fichier contient tout simplement le contenu de la page à savoir quatre panels contenant un type de visualisation généré aléatoirement pour un ensemble de données eux-mêmes choisi aléatoirement.
Ces visualisations seront générées à partir des fichiers "_draw.js_" et "_controlleur.js_" qui sont inclues à la fin du fichier "_index.php_".

### Modèle

Pour finir, le modèle correspond au fichier : **rest.php**

Il possède une seule est unique fonction "_getOpenData($endUrl)_" qui récupère les données de l'open data. 
  
---

Nous n'avons pas encore parlé des parties communes de ces deux parties à savoir la génération de visualisations ainsi que la structure des métadonnées.

## Partie génération de visualisations de données pour un jeu de données spécifiques

Cette partie est assurée grâce au fichier "_draw.php_".

- La fonction "_drawrandomvisualization()_" est la première fonction appelée qui, selon le type de données (HistorisedLocalisableVisualisation, NotHistorisedNotLocalisableVisualisation, NotHistorisedLocalisableVisualisation ou HistorisedNotLocalisableVisualisation), on choisira aléatoirement un type de visualisation selon les types possibles (graph, timeline ou map), puis on appellera la fonction pour afficher le type de visu
    
    Graphe  
    - dans le cas d'un graphe, on va afficher un graphe aléatoire selon les possibilités de graphe renseigné dans les métadonnées 
    - la fonction "_drawGraph()_" sert à dessiner le graphe - on fera appel à la fonction "_parseDataForGraph()_" afin de restructurer les données en gardant uniquement les données que l'on souhaite afficher (renseigné encore une fois dans les métadonnées)
 
## Modèle de metadata

Les métadonnées sont situées dans le dossier "_mataData_".
Pour comprendre comment est constitué un fichier de métadonnées, veuillez vous rendre sur le wiki en suivant le lien ci-dessous :  
https://github.com/HackathonLR2017/Hackathon_2017_LR/wiki/Metadata 
