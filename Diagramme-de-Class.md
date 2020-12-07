## UML
[[https://github.com/de-Pret-Mikael/Escape-the-Dungeon/blob/main/wiki/uml.png]]
 
Labyrinthe : labyrinthe est composé de 4 variables interne, height qui est la hauteur du labyrinthe en cas, width est la largeur du labyrinthe en case, labi est une liste qui sera composé de toute les cellules, wall est une liste qui sera vide à la fin elle est juste là pour créer le labyrinthe aléatoirement.

Cell : cell est composé de 7 variables interne, id qui est l’id de la cellule, Y est la position de y de la cellule, X qui est la position x de la cellule, hero dit si le hero est dans la cellule ou non, wall dis si la cellule est un mur ou non, numb contient le numéro de la cellule (utiliser pour la génération du labyrinthe)
Count est une valeur utiliser pour incrémenter numb à chaque utilisation de cell. Cell est composée que d’une méthode, adjCell() qui permet de donnée un dictionnaire composé de x ou y pour savoir qu’elle cellule est adjacente à la cellule qui a appelé cette fonction

Hero : hero aura trois variables, la première ‘depx’ pour tous ce qui est déplacement horizontale qui sera un integer, ‘depy’ pour ce qui est des déplacements verticaux qui sera aussi un integer et touche qui reçoit l’évènement (« up, down, left, rigth ») qui sera un string.

Coffre : il possèdera 4 variables, 'x' pour la position abscisse du coffre, 'y' pour la position des ordonnée du coffre, 'interieur' est l'objet a l intérieur du coffre, 'ouvert' signale si le coffre a été ouvert.

Photo : il possède 3 paramètre, 'path' chemin du dossier comprenant tout les images a sélectionner, 'photo' un boolean pour savoir si l on veut sous le format photo ou non et 'sizetup' est un tuple qui est composer de la hauteur et largeur.

App : il possède 2 variables, 'laby' est le labyrinthe construit par la class Labyrinthe et 'hero' est le héro construit par la class Hero.