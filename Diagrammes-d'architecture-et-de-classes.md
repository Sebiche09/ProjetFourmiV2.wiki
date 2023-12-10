# Analyse du projet - Diagrammes d'architecture et de classes
## Diagramme de Classe UML
![Blank diagram (1)](https://github.com/Sebiche09/ProjetFourmiV2/assets/149938750/04aff557-ed2e-45b8-8433-45a5bd0fb6ef)
**Légende :**
- **Héritage :** On observe un grand nombre de relations d'héritage dans ce schéma. En effet, une classe `Ant` a été créée comme classe de référence pour les différents types de fourmis (`Soldier`, `Explorer`, `Slaver`, `Slave`, `Nurse`, `Male`, `Queen`). L'utilisation de l'héritage facilite et allège le code, permettant ainsi d'utiliser les paramètres de la classe `Ant` pour toutes les classes enfants. Dans notre modèle, chaque fourmi a un seul type de fourmi, mais il peut y avoir un nombre infini de fourmis dans la classe `Ant`.

- **Relation Reine - Nid :** La présence d'une reine est indispensable au bon fonctionnement de la classe `AntColony`. La relation est représentée avec un losange noir.

- **Relation Reine - Larves :** La reine pond autant de larves qu'elle veut, mais une larve n'appartient qu'à une seule reine. Une fois les larves pondues, la reine n'a plus aucun contrôle sur le larve. Par conséquent la relation est représentée avec une simple flèche.

- **Relation Larves - Nid :** La présence de larves est indispensable au bon fonctionnement de la classe `AntColony`. La relation est représentée avec un losange noir.

- **Relation Fourmis - Nid :** La relation est représentée par un losange blanc. Une colonie peut exister avec une reine et des larves, même si elle ne contient pas nécessairement des fourmis.

**Texte Explicatif :**
Expliquons brièvement les choix faits dans la création des classes. Nous avons donc dans la classe mère (`Ant`) différents attributs indispensables au bon fonctionnement d'une fourmi, tels que son id, sa taille, son type, sa position, etc. Lorsqu'un type de fourmi possède des caractéristiques spécifiques, ces attributs sont spécifiés dans la classe du type de fourmi.

Nous avons ajouté certaines fonctions telles que `eat()`, `dead()` qui, lorsqu'elles sont appelées, permettent de définir des attributs de la classe. La reine possède un attribut `laying_rate` qui gère le spawn des larves. Plus ce `laying_rate` est faible, plus les chances qu'une larve apparaisse sont faibles.

Nous avons créé des dictionnaires pour les fourmis et pour les larves, où nous stockons les informations de chaque fourmi et larve.

## Schéma d'Architecture
![288604226-ced26217-a4b9-4fcc-9d6c-6529f15607f8](https://github.com/Sebiche09/ProjetFourmiV2/assets/149938750/949a25c4-03a9-4c0d-9d3b-528927bd7a67)
**Texte Explicatif :**
Voici un schéma assez simpliste de notre programme. Commençons par le `main`. Lors du lancement du programme, nous avons la possibilité de spécifier des arguments. Ceux-ci sont primordiaux car ils détermineront le type d'application. Si le paramètre `--gui` est introduit, alors le programme lancera l'interface graphique et l'utilisateur interagira directement avec la simulation. Si aucun paramètre ou certains paramètres spécifiques sont introduits, le programme lancera le programme en invite de commande, laissant l'utilisateur introduire des données et modifier des données directement dans l'invite.

Une fois la simulation créée, l'utilisateur modifiera donc certaines valeurs dans l'invite ou dans l'interface graphique qui seront traitées par le programme et ces changements seront affichés instantanément.

