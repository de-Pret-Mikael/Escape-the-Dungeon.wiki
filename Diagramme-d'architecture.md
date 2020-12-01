[[https://github.com/de-Pret-Mikael/Escape-the-Dungeon/blob/main/wiki/architecture.jpg]]

Le jeux a deux façon d'être utilisé soit en console soit en interface graphique.
- pour l'interface graphique le package mainapp qui va appeler application tous ce qui est contenue dans libs.
- pour l interface de commande, le package main appel lui aussi ce qui est contenue dans libs.

Il y a aussi une base de donnée qui reprendra les scores, sauvegarde, nombre de vie, ...