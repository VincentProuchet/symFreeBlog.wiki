### Importance
On tend à se jeter dans le développement des projets personnel sans poser à l'écrit le projet que l'ont a en tête.
les users stories servent à cela, ont se place du point de vue d'un utilisateur pour décrire ce que l'on aurait en utilisant le logiciel
Le truc : 
ceci est un projet back-end en REST, il n'y as pas d'affichage, seulement des données.
ça ne veux pas dire que l'ont ne peux pas appliquer les users stories, seulement qu'ils faut un peux plus d'imagination.<br>
 ex : 
- un utilisateur arrive sur le site , on lui présente une sélection d'article ou les dix derniers.<br>

Si vous regardez dans la documentation de l'API vous verrez un get all articles, certes les fait de ne transmettre que du Json réduit considérablement la taille du transfert mais un blog de plusieurs années à raison de plusieurs articles par semaines verrat vite cette taille exploser, sans compter que charger tous les articles serait du gâchis de bande passante si l'ont considère qu'un visiteur ne regarderas pas plus de trois ou quatre articles.
Cette user storie décrit parfaitement le fait qu'il faudra un controller pour récupérer la sélection (et donc les moyens de la créer et sauvegarder) ou les dix derniers articles.

 - un utilisateur doit pouvoir s'authentifier.
 - un utilisateur authentifié comme REDACTOR doit pouvoir créer/rédiger et publier/dé-publier/supprimer des articles.
 - un utilisateur authentifié doit pouvoir commenter un article.
 - Un utilisateur non authentifié ne doit PAS pouvoir : <br> créer/modifier/publier/dé-publier/supprimer ou commenter un/des articles.