# Analyse du projet - Diagrammes d'architecture et de classes
## **diagramme de classe UML**
![Blank diagram (1)](https://github.com/Sebiche09/ProjetFourmiV2/assets/149938750/86e15a93-621a-424b-bf9f-66e435b47e0b)
### Légende : 
- Héritage 

   On observe un grand nombre de relation héritage dans ce schéma. En effet, nous avons crée une classe Ant, celle ci est la classe référante aux différents type de fourmis (Soldier, Explorer, Slaver, Slave, Nurse, male, Queen). Nous utilisons une classe héritage afin de faciliter et rendre plus léger le code, cela permet donc d'utiliser les paramètres de la classe Ant à toutes les classes enfants.
Dans notre modèle, chaque fourmi n'a qu'un seul type de fourmi mais il peut y avoir un nombre infini de fourmi dans la classe Ant

- Relation reine - nid

    Dans cette relation, le nid ne peut exister sans une reine et par conséquent, si aucun objet reine n'est crée, la colonie et donc la simulation ne sera pas créee. La relation est donc représenté avec un losange noir.

- Relation reine - larves

    Dans cette relation, la reine pond autant de larves qu'elle veut mais une larve n'appartient qu'a une seule reine. Sans la reine, il est évidemment logique qu'aucune larve ne peut exister, c'est pour cela que la relation est représenté avec un losange noir.

- Relation larves - nid

    Dans cette relation nous observons un losange noir ce qui signifie que sans larves, nous ne pourront jamais avoir de colonie. En effet, un reine seule dans sa colonie ne représente pas une colonie. Par conséquent, les larves sont obligatoire au bon fonctionnement de la classe AntColony

- Relation fourmis - nid

    Cette relation est représenté par un losange blanc. en effet, la fourmi n'est pas nécessaire à la colonie, si une colonie possède une reine et des larves, alors celle ci est déjà considéré comme une colonie.

### Texte explicatif

Expliquons brievement les choix fait dans la création des classes, nous avons donc dans la classe mère différents attributs indispensable au bon fonctionnement d'une fourmi comme son id, sa taille, son type, sa position, ...
Lorsqu'un type de fourmi possède des caractéristiques spécifiques à elle, alors les attributs seront spécifiés dans la classe du type de fourmi. 
Nous avons ajouté certaines fonctions tel quel eat(), dead() qui lorsqu'elles sont appelées, permettent de définir des attributs de la classe.

La reine possède un attribut laying_rate qui gère le spawn des larves. Plus ce laying_rate sera faible, plus les chances qu'une larve apparaisse soit faible.

Nous avons crée des dictionnaires pour les fourmis et pour les larves, nous stockons à l'intérieur les informations de chaque fourmis et larves.