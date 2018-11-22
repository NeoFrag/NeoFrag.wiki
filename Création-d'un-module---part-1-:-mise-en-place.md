# Cas pratique

Dans cet exemple, nous créerons le module appelé "_tournament_".
Les fonctionnalités suivantes seront développées : 
1. Gestion (création, mise à jour, suppression) de tournois depuis l'interface d'administration
2. Page spécifique pour la visualisation des tournois créés
3. Synchronisation avec le calendrier et les matchs
4. Synchronisation avec les comptes utilisateurs

## Création du fichier de base 

1. Créer un nouveau répertoire dans "_neofrag-cms/modules/_" portant le nom (en anglais) du module à créer
2. Dans ce nouveau répertoire, créer un fichier "nom_du_module.php" selon le nom du module choisi, exemple __tournament
.php__. Voici le mien, à adapter selon vos besoins :

```
<?php
/**
 * https://neofr.ag
 * @author: BuRner <burner@live.be>
 */

namespace NF\Modules\Tournament;

use NF\NeoFrag\Addons\Module;

class Tournament extends Module
{
    protected function __info()
    {
        return [
            'title'       => 'Tournament',
            'description' => '',
            'icon'        => 'fa-sitemap',
            'link'        => 'https://neofr.ag',
            'author'      => 'BuRner <contact@neofrag.com>',
            'license'     => 'LGPLv3 <https://neofr.ag/license>'
        ];
    }
}
```

Explication du contenu du fichier :
1. PHPDoc (https://fr.wikipedia.org/wiki/PHPDoc)
2. namespace (http://php.net/manual/fr/language.namespaces.php)
3. function __info() : fonction propre à NeoFrag
    1. _icon_ (https://fontawesome.com/v4.7.0/)
    2. _license_ (https://choosealicense.com/)

## Ajout en base de données

`` INSERT INTO nf_addon (type_id, name, data) VALUES (1, 'tournament', 'a:1:{s:7:\"enabled\";b:1;}') ``

Explications : 
- _type_id = 1_ : correspond à un addon de type "module". Pour voir les autres types disponibles, se référer à la table 
_nf_addon_type_
- _name_ : nom du module
- _data_ : correspond à la serialization d'un objet PHP en base de données (voir: http://php.net/manual/class
.serializable.php)

Attention, il peut être nécessaire de rajouter le nom de la base de données devant le nom de la table dans la requête
 SQL précédente : __neofrag.nf_addon__

Première étape terminée, le module apparait dans la liste des addons disponibles. Mais pour le moment, il ne fait 
rien du tout.
Rendez-vous au chapitre suivant pour rendre notre module utile et lui ajouté des fonctionnalités !