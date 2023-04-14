# Mais Pourquoi ?
Je viens de terminer une après-midi infâme sans parvenir à comprendre pourquoi doctrine refusait de valider mes entités 
et je viens de trouver la solution
alors je créer cette page pour recenser les problèmes rencontrés, surtout ceux dont la solution n'existe pas sur le web
parce qu'elle est trop simple 

## Des problèmes et leurs solutions

### Doctrine ne valide pas ton schéma et te dit qu'il ne peux importer ta classe parce qu'elle existe déjà 
J'implémentais la classe/Entity Role et avant de l'envoyer sur la base de données je voulais valider mes entités et leurs relations <Br>
car la relation User -> Role est : User < 1,n ----- 1,n > Role <br>
donc c'est une ManyToMany et c'est la première du projet en plus d'être ma première en Doctrine
et là ça me rejete avec un : 
```
Fatal error: Cannot redeclare class src\AppBundle\Entity\Role in F:\dev\php\symfreeblog\src\AppBundle\Entity\Role.php on line 15
20:07:44 ←[31mCRITICAL ←[39m ←[33m[php]←[39m Fatal Compile Error: Cannot redeclare class src\AppBundle\Entity\Role ←[0;38;5;208m[←[m←[0;38;5;208m"←[38;5;113mexception←[0;38;5;208m
" => ←[38;5;38mSymfony\Component\Debug\Exception\FatalErrorException←[0;38;5;208m { ÔÇª}←[m←[0;38;5;208m]←[m

←[33mIn Role.php line 15:←[39m
←[37;41m                                                                   ←[39;49m
←[37;41m  Compile Error: Cannot redeclare class src\AppBundle\Entity\Role  ←[39;49m
←[37;41m                                                                   ←[39;49m
```

j'ai tenté de renommer la classe, le fichier ---> echec <br>
j'ai tenté de supprimer la relation et le problème disparait mais j'ai besoin de cette relation donc je me plonge dans la doc de doctrine pour trouver la solution je fouille même le web.<br>
ce n'est que vers 22h20 que je trouve la solution <br>
mon fichier commençais par 
```<?php
namespace src\AppBundle\Entity;
```
au lieu de 
```<?php
namespace AppBundle\Entity;
```
après correction, remise en place de tout ce que j'avais modifié en tentant de résoudre ce problème puis
des tests par la validation de doctrine et la mise en place de la relation ManyToMany unidirectionnelle. <br>
Voilà que j'écris cette entrée dans mon wiki pour guider ceux qui chercheraient 
et pour me souvenir de toujours, toujours revérifier mon namespace. <br>
je n'ai plus qu'a faire un commit et aller me coucher <br>