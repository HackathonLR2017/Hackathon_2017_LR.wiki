# Metadata

Les métadonnées sont utilisées pour aider notre solution à dessiner la visualisation de manière adapté pour chaque jeu de données. Il faudra donc réaliser un fichier métadonnées par donnée. Néanmoins, si un jeu de données et semblable à un autre, on pourrait envisager de réaliser un fichier métadonnées pour un ensemble de données.

Voici comment est structuré un fichier métadonnées : 

```javascript
{
    "dataType": "String", // Type de données possible : NotHistorisedLocalisable, HistorisedLocalisable, HistorisedNotLocalisable, NotHistorisedNotLocalisable 
    "link": "String", // Ligne à supprimer pour la version finale.
    // Options concernant les graphes
    "graph":{
        "possibleGraphs": ["String"], // Liste de graphe qui seront modélisé, valeur possible : "pie", "bar", "doughnut", "horizontalBar".
        "dataComposition": {
            "title": "String", // Titre à afficher sur le graphe
            "description": "String", // Description du jeu de donnée qui sera situé en dessous du graphe.
            "excludeLines": ["String"], // Liste d'élément à ne pas afficher dans le graphe
            "selectList": "String", // L'élément qui sera présent dans la barre de sélection
            "onlyOneElement": "String" // Si l'on veut afficher un seul élément par objet comme par exemple afficher toutes les places disponibles par parking
        }
    },
    // Options concernant les lignes temporelle
    "timeline":{

    },
    // Options concernant la cartographie
    "map":{

    },
    // Options concernant les tableaux
    "table":{
        "dataComposition":{
            "title": "String", // Nom du tableau
            "keys_list": ["String"], // Les éléments du tableau 
            "value_list": ["String"] // Texte à afficher pour chaque élément du tableau précédent 
        }
    }
}
```

Et voici un exemple de fichier utilisé pour les places de parking disponibles : 

```javascript
{
    "dataType": "NotHistorisedLocalisable",
    "link": "disponibilite_parking",
    "graph":{
        "possibleGraphs": ["pie", "bar", "doughnut", "horizontalBar"],
        "dataComposition": {
            "title": "Places disponibles",
            "description": "",
            "excludeLines": [],
            "selectList": "dp_libelle",
            "onlyOneElement": "dp_place_disponible"
        }
    },
    "timeline":{

    },
    "map":{

    },
    "table":{
        "dataComposition":{
            "title": "Places disponibles",
            "keys_list": ["dp_libelle", "dp_place_disponible", "dp_date"],
            "value_list": ["Parking", "Places disponibles", "Dernière mise à jour"]
        }
    }
}
```