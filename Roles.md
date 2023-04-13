La sécurité de Symfony demande d'implémenter des rôles pour les différents accès, on peux même définir une hiérarchie.

on peux les définir ainsi : 

```
- OWNER      # propriétaire du site 
- ADMIN      # administrateur
- REDACTOR   # un rédacteur d'article 
- MODO       # modérateur
- USER       # utilisateur
- ANON       # utilisateur sans compte/non authentifié
```

l'ordre donne leur hiérarchie. 
dans un premier temps seuls OWNER et ANON seront implémentés dans leurs accès 
puisque mon utilisation ne permettras pas aux visiteur de poster de commentaires.