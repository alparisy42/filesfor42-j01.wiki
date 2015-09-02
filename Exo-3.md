commande principal: wc *

edit:
- nombre de fichiers : # find ./ -type f | wc -l
- nombre de dossiers : # find ./ -type d | wc -l

find . | wc -l

plus simple encore 
a=5; 
b=7; 
let c=a+b; 
écho $c;