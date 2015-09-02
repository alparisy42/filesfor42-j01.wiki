commande principal: wc *

edit:
Tu peux rechercher facilement tous les fichiers/dossiers contenus dans un répertoire ainsi que dans tous ses sous-répertoire avec 'find'. Par exemple :
- nombre de fichiers : # find ./ -type f | wc -l
- nombre de dossiers : # find ./ -type d | wc -l

Sinon j'utilise également souvent la commande 'du' pour connaitre la taille totale d'un dossier.
Exemples : # du -sh . ou # du -sh *