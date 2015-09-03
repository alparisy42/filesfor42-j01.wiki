Exercice 01 : print_groups

cat file.txt |sort | cut -d, -f 1 | tr "éX" "ex"
Remplace Stéphanie par Stephanie	et	 Xavier	par xavier

commande wc pour calculé le nbr de mots, carractere etc:		wc file.txt
wc * donne le resultat de tout les fichier dans le dossier.

En revenant sur le grep, avec l'annuaire: cat fie.txt | grep Thomas | wc -l
donc, on affiche plus la liste de tout les mathieu, mais on compte combien de ligne sa fait.

commande File:
file file.txt	donne des info sur le fichier ex, utf-8, unicode text etc.

commande Ifconfig:
donne des info sur le reseau dont l'adresse mac etc.

commande bc:
calcule ex, 2+6=8	ou 	echo " 1 + 2 " | bc , qui afiche 3.

commande find . :
elle cherche les fichier contenant un " . "	ou 	find /usr -name "ls*" , il nous filtre les fichier ls

commande Env:
donne des info d'envirronement, modifier les script shell.
pour crée une nouvelle variable: export LINE=3 , donc si on tape plustard echo $LINE , cela affichera 3
Une variable de shell peut être exportée pour devenir une variable d'environnement grâce à la commande export. 

Pour créer la variable d'environnement « EDITOR » et lui assigner la valeur « nano », plusieurs méthodes peuvent être utilisée. Voici celle que nous proposons :

EDITOR=nano
export EDITOR

http://www.commentcamarche.net/systemes/variables-environnement.php3#unix

id -Gn $USER | tr " " "," | tr -d "\n" *on enleve le retour a la ligne*

MODIFICATION: le bon code est FT_USER 

id -Gn FT_USER | tr " " "," | tr -d "\n" 