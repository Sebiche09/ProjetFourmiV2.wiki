# Spécifications de Sébastien Vleminckx

## 1. `run_simulation_cli(ant_colony, simulation_time)` 
   - [src/main.py](https://github.com/Sebiche09/ProjetFourmiV2/blob/main/src/main.py)
   - Exécute une simulation en mode ligne de commande d'une colonie de fourmis pendant une période donnée.

   **PRE:**
   - `ant_colony` est une instance valide de la classe AntColony.
   - `simulation_time` est un nombre entier représentant la durée de la simulation en secondes.

   **POST:**
   - La simulation de la colonie de fourmis est exécutée pendant la durée spécifiée.
   - Aucune modification permanente de l'état de la colonie n'est effectuée par cette fonction.
   - Affiche le nombre de larves et de fourmis à la fin de la simulation.

   *Signature de validation :* Sébastien Vleminckx

## 2. `lay_eggs(self)`
   - [src/simulation/ant.py](https://github.com/Sebiche09/ProjetFourmiV2/blob/main/src/simulation/ant.py)
   - Simule la ponte d'œufs par la reine.

   **PRE:**
   - La reine existe.

   **POST:**
   - Si le nombre aléatoire généré est inférieur au taux de ponte (`laying_rate`),
   une nouvelle larve est créée avec un identifiant unique et renvoyée.
   - Si aucune nouvelle larve n'est créée, la méthode renvoie None.

   *Signature de validation :* Sébastien Vleminckx

## 3. `generate_noise_map(width, height, scale, octaves, persistence, lacunarity, seed)`
   - [src/simulation/ant.py](https://github.com/Sebiche09/ProjetFourmiV2/blob/main/src/simulation/noise_map.py)
   - Génère une carte de bruit en 2D.

   **PRE:**
   - `width` et `height` sont des entiers positifs représentant les dimensions de la carte.
   - `scale` est un flottant positif, `octaves`, `persistence` et `lacunarity` sont des entiers positifs.
   - `seed` est un entier, utilisé comme base pour la génération pseudo-aléatoire.

   **POST:**
   - Retourne une carte de bruit 2D normalisée entre 0 et 1.
   - La carte de bruit est représentée sous la forme d'une liste de listes avec les dimensions `width` x `height`.

   *Signature de validation :* Sébastien Vleminckx

## 4. `check_color_and_adjust(x, y, move, count, window_width, window_height, screen)`
   - [src/simulation/intelligence/simple_ai.py](https://github.com/Sebiche09/ProjetFourmiV2/blob/main/src/simulation/intelligence/simple_ai.py)

    Fonction pour vérifier la couleur sous la fourmi et ajuster le mouvement en conséquence.

    **PRE:**
    - `x` et `y` sont les coordonnées actuelles de la fourmi.
    - `move` est un flottant représentant la direction actuelle de la fourmi.
    - `count` est un entier représentant un compteur.
    - `window_width` et `window_height` sont des entiers représentant la largeur et la hauteur de la fenêtre.
    - `screen` est la surface de la fenêtre de simulation.

    **POST:**
    - Vérifie la couleur sous la fourmi sur la surface de la fenêtre.
    - Si la couleur correspond à une zone de creusage (vert), ajuste le mouvement en conséquence.
    - Si la couleur est différente, la fourmi continue dans la direction actuelle.
    - Les nouveaux `move` et `count` sont renvoyés après ajustement.

   *Signature de validation :* Sébastien Vleminckx
