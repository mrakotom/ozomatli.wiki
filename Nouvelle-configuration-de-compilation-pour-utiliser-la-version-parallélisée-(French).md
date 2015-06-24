## Création d'une nouvelle configuration

Dans _Project explorer_, clique-droit sur _ozomatli_ puis aller dans _Properties_. 

Dans_ C/C++ Build_, cliquer sur _Manage Configurations…_ .

Dans la nouvelle fenêtre, cliquer sur le bouton _New…_ .

Dans la nouvelle fenêtre _Create New Configuration_, ajouter le nom **openmp** dans la partie _Name_ et ce qu'elle fait dans la partie _Description_. Dans _Copy setting form_, selectionner _Existing configuration_ en prenant **Release**. Pour finir, cliquer sur _OK_.

Selectionner ensuite **openmp** dans la fenêtre précédente puis cliquer sur _Set Active_. Pour finir, cliquer sur _OK_.

A nouveau, dans _C/C++ Build_, mettre Configuration sur **openmp**. Ensuite, aller dans le sous-menu à gauche _Settings_ puis dans la partie _Tool Settings_, selectionner _Miscellanous_ dans _GCC C++ Compiler_. Dans _Other flags_, ajouter le flag **-DOPENMP** à la liste. Toujours dans _Tool Settings_, cliquer sur _GCC C++ Linker_ puis dans la partie _Libraries_, ajouter **gomp** et remplacer **lpaggreg** par **openmplpaggreg**. Aller suite dans l'onglet _Build Artifact_ et ajouter **-openmp** à la suite de **{PROJNAME}** dans _Artifact name_. Pour finir, cliquer sur _OK_.

Dans Project explorer, clique-droit sur _ozomatli_ et cliquer sur _Build Project_ pour compiler.

## Mise à jour du makefile

On modifie ensuite le makefile se trouvant le répertoire _ozomatli_.
Ajout des lignes :

    openmp :
    	(cd openmp; make)

    install-openmp:
    	cp openmp/${OBJ}-openmp /usr/bin/

Dans _.PHONY_, ajout de la règle **release-openmp** et **install-openmp**.

Dans la cible _clean_, ajout de la ligne :

    (cd openmp; make clean)
