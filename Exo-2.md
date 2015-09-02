https://openclassrooms.com/courses/reprenez-le-controle-a-l-aide-de-linux/rechercher-des-fichiers

peut etre:    find -name "*.sh"

edit: Comme nous n'avons pas précisé où rechercher, find a cherché dans le répertoire dans lequel nous nous trouvions et dans ses sous-répertoires. Le ~

Q: Et si je veux rechercher sur tout le disque dur, et pas seulement dans un dossier ?

R: Facile, il suffit d'indiquer le répertoire racine /. Je vous rappelle que sous Linux, tous les dossiers sont situés dans un sous-niveau de /. C'est un petit peu l'équivalent du C: sous Windows.

Utilisation recomandé [peut etre!] :
-type d : pour rechercher uniquement des répertoires (directories) ;
-type f : pour rechercher uniquement des fichiers (files).

find . -name "*.sh" -print | sed s/.sh//

find . -name "*.sh" -print | sed s~./~~ | sed  "s/\.sh//"

find . -iname "*.sh" | sed s#./## | sed  "s/\.sh//" | rev | cut -d '/' -f1 | rev