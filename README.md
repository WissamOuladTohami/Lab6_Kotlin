# Lab 6 – Créer des classes et calculer un score de jeu

## Objectifs
À la fin de ce lab, l’étudiant est capable de :
- Définir une classe `Player` pour stocker des informations sur un joueur
- Ajouter des propriétés de score : `totalScore` et `personalBestScore`
- Créer une classe `Scores` pour calculer le meilleur score (personal best)
- Simuler plusieurs niveaux pour deux joueurs, déterminer le gagnant et afficher le résultat

## Étape 1 – Créer la classe Player
- But : stocker le prénom et le nom du joueur
- Ajouter une méthode pour retourner le nom complet

## Étape 2 – Instancier deux joueurs et tester `fullName()`
- Créer deux objets `Player`  
- Afficher leur nom complet pour vérifier la méthode `fullName()`

## Étape 3 – Ajouter les propriétés de score dans Player
- Chaque joueur doit mémoriser :
  - `totalScore` : somme des scores des niveaux
  - `personalBestScore` : meilleur score obtenu sur un niveau

## Étape 4 – Créer la classe Scores
- Fonction qui retourne le meilleur score entre :
  - `best` : meilleur score actuel
  - `current` : score du niveau joué
- Permet de mettre à jour le `personalBestScore` d’un joueur

## Étape 5 – Simuler 3 niveaux pour un joueur
- Exemple : scores des niveaux pour p1 : 20, 35, 25
- Mettre à jour `totalScore` et `personalBestScore` à chaque niveau
- Afficher le score total et le meilleur score du joueur

## Étape 6 – Faire la même chose pour le 2ᵉ joueur
- Exemple : scores des niveaux pour p2 : 15, 30, 10
- Mettre à jour `totalScore` et `personalBestScore` pour ce joueur également

## Étape 7 – Déterminer le gagnant
- Comparer `totalScore` des deux joueurs
- Règle simple :
  - Si `p1.totalScore >= p2.totalScore` → p1 gagne
  - Sinon → p2 gagne

## Étape 8 – Afficher le résultat final
- Afficher deux informations :
  - Le nom du joueur gagnant avec le score combiné
  - Son meilleur score personnel (`personalBestScore`)

## Concepts abordés
- Définition de classes et objets
- Propriétés et méthodes
- Mise à jour des valeurs avec des fonctions auxiliaires
- Simulation d’un jeu multi-niveaux
- Comparaison et affichage des résultats

## Screenshots : 

<img width="1329" height="155" alt="6" src="https://github.com/user-attachments/assets/d9a1a972-340e-43a3-9d03-6b8dbe43dc16" />

