Bien sûr, voici la version en Markdown pour une meilleure lisibilité :

**Spécifications de Maxime Delcorte**

1. **Spécification 1 : `main(ant_colony)`**
   - **Emplacement :** [src/main.py](https://github.com/Sebiche09/ProjetFourmiV2/blob/main/src/main.py)
   - **Fonction principale pour lancer la simulation de gestion d'une colonie de fourmis.**
   - **PRE :**
      - `ant_colony` est une instance valide de la classe `AntColony`.
   - **POST :**
      - La fonction permet à l'utilisateur de choisir entre lancer une simulation en mode GUI ou en mode CLI.
      - Affiche les types de fourmis générés pendant la simulation si l'utilisateur le demande.
      - La simulation continue tant que l'utilisateur souhaite poursuivre.
   - **Signature de validation :** *Maxime Delcorte*

2. **Spécification 2 : `move(x, y, count, move, window_width, window_height)`**
   - **Emplacement :** [src/simulation/intelligent/simple_ai.py](https://github.com/Sebiche09/ProjetFourmiV2/blob/main/src/simulation/intelligence/simple_ai.py)
   - **Fonction de mouvement pour les fourmis mâles.**
   - **PRE :**
      - `x` et `y` sont les coordonnées actuelles de la fourmi.
      - `count` est un entier représentant le compteur de mouvement.
      - `move` est un flottant représentant la direction actuelle de la fourmi.
      - `window_width` et `window_height` sont les dimensions de la fenêtre de simulation.
   - **POST :**
      - Retourne les nouvelles coordonnées, le nouveau compteur de mouvement et la nouvelle direction.
      - La logique de mouvement spécifique aux mâles est gérée dans cette fonction.
      - Les nouvelles coordonnées sont calculées en fonction de la direction actuelle et du compteur de mouvement.
      - Si la fourmi atteint les bords de la fenêtre, elle change de direction de manière aléatoire.
   - **Signature de validation :** *Maxime Delcorte*

3. **Spécification 3 : `action()`**
   - **Emplacement :** [src/simulation/intelligence/advanced_ai.py](https://github.com/Sebiche09/ProjetFourmiV2/blob/main/src/simulation/intelligence/advanced_ai.py)
   - **Logique d'action pour les fourmis soldats.**
   - **POST :**
      - Gère la logique d'action spécifique aux soldats.
      - Cela peut inclure des comportements offensifs, défensifs ou d'autres interactions.
      - Cette fonction peut être appelée à chaque itération de la simulation pour mettre à jour l'état des soldats.
   - **Signature de validation :** *Maxime Delcorte*

4. **Spécification 4 : `check_color_and_adjust(x, y, move, count, screen, noise_map, digging_list)`**
   - **Emplacement :** [src/simulation/intelligence/advanced_ai.py](https://github.com/Sebiche09/ProjetFourmiV2/blob/main/src/simulation/intelligence/advanced_ai.py)
   - **Fonction pour vérifier la couleur sous la fourmi et ajuster le mouvement en conséquence.**
   - **PRE :**
      - `new_x` et `new_y` sont les nouvelles coordonnées de la fourmi.
      - `angle` est un flottant représentant la direction actuelle de la fourmi.
      - `distance` est un flottant représentant la distance à parcourir.
      - `window` est la surface de la fenêtre de simulation.
      - `digging_list` est une liste contenant les coordonnées des zones de creusage.
   - **POST :**
      - Vérifie la couleur sous la fourmi sur la surface de la fenêtre.
      - Si la couleur correspond à une zone de creusage, ajuste le mouvement en conséquence.
      - Si la couleur est différente, la fourmi continue dans la direction actuelle.
      - Les nouvelles coordonnées et le nouvel angle sont renvoyés après ajustement.
   - **Signature de validation :** *Maxime Delcorte*



















































