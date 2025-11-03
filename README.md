Question 1

On stocke Quantité de produits reçue : c’est une variable dont le rôle est de connaître le nombre de produits reçus chaque jour dans le stock.

On stocke Quantité de produits vendue : c’est une variable qui permet de savoir combien de produits sont vendus chaque jour.

On stocke Le stock actuel : c’est une variable utilisée pour connaître la quantité restante en stock à la fin de chaque journée.

On stocke ATTENTION : c’est une chaîne de caractères servant à afficher un message d’alerte lorsque le stock atteint ou passe sous le seuil défini.

On stocke ERREUR : c’est une chaîne de caractères utilisée pour afficher un message d’erreur lorsque le stock devient négatif.

On stocke jour : c’est une variable permettant de suivre le numéro du jour dans la simulation.

On stocke le stock initial : c’est une variable qui indique la quantité disponible au début de la simulation.

On stocke le seuil d’alerte : c’est une variable qui définit le niveau minimal de produits à conserver dans le stock.

On stocke simulationEnCours : c’est une variable booléenne dont le rôle est d’arrêter le programme si le stock devient négatif.

Question 2

Pour afficher les messages d’alerte et d’erreur, on utilise une structure conditionnelle.

Son rôle est d’imposer des conditions afin de contrôler le déroulement de la simulation.

Ce type de structure est adapté car il permet de vérifier deux situations précises :

Si le stock est inférieur ou égal au seuil d’alerte, un message d’avertissement est affiché.

Si le stock devient négatif, un message d’erreur est affiché et la simulation s’arrête.

Question 3 — Algorithme ( Pseudo-code )
Variables :
le stock initial, le seuil d’alerte, nombre de jours à simuler, produits reçus, produits vendus, le stock actuel, jour : entier

ERREUR, ATTENTION : chaînes de caractères

simulationEnCours : booléen

Début :
Afficher ("Quel est le stock initial ?")
Lire le stock initial

Afficher ("Quel est le seuil d’alerte ?")
Lire le seuil d’alerte

Afficher ("Combien de jours doit durer la simulation ?")
Lire le nombre de jours

stockActuel ← stockInitial
simulationEnCours ← vrai

Tant que simulationEnCours = vrai et que jour ≤ nombre de jours faire
    Afficher ("Jour ")
    Afficher ("Quantité de produits reçue ?")
    Lire produits reçus
  

   Afficher ("Quantité de produits vendue ?")
    Lire produits vendus

  stockActuel ← stockActuel + produits reçus − produits vendus
    Afficher ("Le stock actuel ")

   Si stockActuel ≤ seuilAlerte
        Afficher ("ATTENTION : le stock est sous le seuil d’alerte !")

   Si stockActuel < 0
        Afficher ("ERREUR : le stock est négatif. Simulation arrêtée.")
        simulationEnCours ← faux
        
 Tant que

Si simulationEnCours = vrai
    Afficher ("Simulation terminée. Stock final ")

Fin



