La sécurité de Symfony demande d'implémenter des rôles pour les différents accès, on peux même définir une hiérarchie.

on peux les définir ainsi : 

1. OWNER  # propriétaire du site 
2. ADMIN  # administrateur
3. MODO   # modérateur
4. USER   # utilisateur
5. ANON   # utilisateur sans compte/non authentifié

l'ordre donne leur hiérarchie. 
dans un premier temps seuls OWNER et ANON seront implémentés dans leurs accès 
puisque mon utilisation ne permettras pas aux visiteur de poster de commentaires.