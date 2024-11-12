L'objectif est de faire un programme qui fait une discrétisation pour les variables continues et un groupement de valeur pour les variables catégorielles. 

un squelette de programme à été fait umodl c'est uen copie de khisto


Le programme prendra en entrée un fichier de donnée avec 3 colonnes : VARIABLE,traitement et cible
et en sortie le donnera un fichier json avec la distribution des valeurs et le résultats de discrétisation

exemple de sortie sur data2.txt

			{
				"lowerBounds": [0.5,1.5,2.5,3.5],
				"upperBounds": [1.5,2.5,3.5,4.5],
				"lengths": [1,1,1,1],
				"frequencies": [50,50,50,50],
				"probabilities_0": [0.0,1.0,0.0,1.0],
				"probabilities_1": [1.0,0.0,1.0,0.0],
			}

étapes : 
* faire un programme "bouchon" qui prend en argument 2 fichier_entrée et un fichier sortie 
* lire le fichier entrée et le mettre chacune des 3 variables dans une structure de type KWFrequencyTable
* * mettre VAR et CIBLE dans KWFrequencyTable et appliquer KWDiscretizerMODL::Discretize
**  mettre VAR et CIBLE dans KWFrequencyTable et appliquer KWGrouperMODL::Group
* MODIFIER KWFrequencyTable  pour prendre en compte la varible TRaitement
* MODIFIER KWDiscretizerMODL et 



 



