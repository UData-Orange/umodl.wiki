


L'objectif est de faire un programme qui fait une discrétisation pour les variables continues et un groupement de valeur pour les variables catégorielles. 

un squelette de programme à été fait umodl c'est uen copie de khisto


Le programme prendra en entrée : 
*  un fichier kdic de description des données avec au moins K variables, K>=3 (colonnes) : (K-2) VARIABLES, une variable traitement et une variable cible
*  un fichier CSV des données correspondant aux KDIC
* la variable de traitement de type categoriel qui devra avoir au moins 2 valeur distinctes
* la variable CIBLE de type catégoriel qui devra avoir 2 valeur distinctes, on prendra comme référence la valeur la moins fréquentes
* une liste d'option : 
  * prefix : le préfixe des fichier de sortie par default ""
  * method : nom de la méthode utiliser par defaut UMODL
Le programme  en sortie donnera  :
* un fichier json avec la distribution des valeurs
* un fichier kdic du résultat de la discrétisation et groupement de valeur

exemple de sortie sur data2.txt "A cOMPLETER"

			{
				"Target": ["0","1"],
				"Traitement": ["T1","T2"],				
				"lowerBounds": [0.5,1.5,2.5,3.5],
				"upperBounds": [1.5,2.5,3.5,4.5],
				"lengths": [1,1,1,1],
				"frequencies": [50,50,50,50],
				"frequencies_T1": [25,0,25,0,0,25,0,25],
				"frequencies_T2": [0,25,0,25,0,25,0,25],
			}

étapes : 
1. faire un programme "bouchon" qui prend en argument les 2 fichier_entrée et les 2 fichiers de sortie
2. lire le kdic et verifier si il correspond au spec : 
   * Avoir une variable categoriel pour la cible,  
   * Avoir une variable categoriel pour le traitement,  
   * Avoir au moins une variable categoriel ou Numerical pour l'analyse,  
3. lire le fichier entrée et des statiques non supervisé pour chaque variables
4. A partir de ces stat valider si on peut faire l'analyse : 
   * Avoir une variable categoriel pour la cible avec 2 valeurs  
   * Avoir une variable categoriel pour le traitement avec au moins 2 valeurs   
   * Avoir au moins une variable categoriel ou Numerical pour l'analyse, avec au moins 2 valeurs  
5. construire une fonction qui à partir de 3 variables (VAR,cible et traitement construis) le KWTupleTable (VAR et CIBLE"_"TRAITEMENT) et les KWFrequencyTable pour chaque traitements.
6. construire les objets de discretisation KWDiscretizerUMODL et KWGrouperUMODL en prenant en compte les KWFrequencyTable d'une variables. pour commencer on fera juste une simple discretisation 
   * mettre VAR et CIBLE dans KWFrequencyTable et appliquer KWDiscretizerMODL::Discretize
   *  mettre VAR et CIBLE dans KWFrequencyTable et appliquer KWGrouperMODL::Group
7. MODIFIER KWFrequencyTable  pour prendre en compte la varible TRaitement
8. MODIFIER KWDiscretizerMODL et 


 



