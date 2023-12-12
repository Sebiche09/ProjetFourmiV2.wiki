
**Spécifications de Florian Scalais**

1. **Spécification 1 : `move(x, y, count, move, window_width, window_height)`**
   - **Emplacement :** [src/simulation/intelligence/advanced_ai.py](https://github.com/Sebiche09/ProjetFourmiV2/blob/main/src/simulation/intelligence/advanced_ai.py)
   - **Logique de mouvement pour les fourmis soldats.**
   - **PRE :**
      - `x` et `y` sont les coordonnées actuelles de la fourmi.
      - `count` est un entier représentant le compteur de mouvement.
      - `move` est un flottant représentant la direction du mouvement.
      - `window_width` est la largeur de la fenêtre de simulation.
      - `window_height` est la hauteur de la fenêtre de simulation.
   - **POST :**
      - Effectue le mouvement de la fourmi soldat en fonction de la logique définie.
      - Les nouvelles coordonnées, le nouveau compteur de mouvement et la nouvelle direction sont renvoyés.
   - **Signature de validation :** *Florian Scalais*

2. **Spécification 2 : `action()`**
   - **Emplacement :** [src/simulation/intelligence/simple_ai.py](https://github.com/Sebiche09/ProjetFourmiV2/blob/main/src/simulation/intelligence/simple_ai.py)
   - **Fonction d'action pour les fourmis mâles.**
   - **POST :**
      - La logique d'action spécifique aux mâles est gérée dans cette fonction.
      - Pour les fourmis mâles, il peut s'agir de interactions spécifiques ou de comportements particuliers.
      - Cette fonction peut être appelée à chaque itération de la simulation pour mettre à jour l'état des fourmis mâles.
   - **Signature de validation :** *Florian Scalais*

3. **Spécification 3 : `run_simulation_gui(ant_colony)`**
   - **Emplacement :** [src/gui.py](https://github.com/Sebiche09/ProjetFourmiV2/blob/main/src/gui.py)
   - **Exécute une simulation graphique d'une colonie de fourmis.**
   - **PRE :**
      - `ant_colony` est une instance valide de la classe `AntColony`.
   - **POST :**
      - Lance une simulation graphique de la colonie de fourmis avec une interface utilisateur.
      - Aucune modification permanente de l'état de la colonie n'est effectuée par cette fonction.
   - **Signature de validation :** *Florian Scalais*