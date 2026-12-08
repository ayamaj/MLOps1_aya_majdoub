# Réflexion

## Quel est le meilleur des trois modèles ? Peut-on le prouver avec certitude ?

L'essai 3 obtient l'accuracy la plus élevée sur le jeu de test utilisé (1,00 contre 0,99 pour les essais 1 et 2). Cela ne prouve pas qu'il est le meilleur en général : la comparaison repose sur un seul découpage train/test. Une validation croisée et d'autres mesures seraient nécessaires pour mieux comparer les modèles.

## Peut-on redonner exactement le modèle de l'essai 1 ?

Oui. Git conserve les versions du notebook dans des commits séparés. Il suffit de retrouver le commit de l'essai 1 avec `git log` et de restaurer le notebook depuis ce commit.

## Un camarade obtiendra-t-il exactement le même résultat avec le CSV et le code ?

Ce n'est pas garanti si les environnements ou les versions des bibliothèques diffèrent. Les graines aléatoires fixées rendent l'expérience reproductible dans des conditions identiques, mais il faut aussi maîtriser l'environnement logiciel pour garantir les mêmes résultats.

## TP3

### Quel est le meilleur modèle ? Peut-on le prouver ?

MLflow permet de trier les essais par score F1 et de conserver leurs paramètres et résultats. Les essais 1 et 3 sont à égalité dans cette expérience ; l'essai 3 est préférable car il utilise moins de variables.

### Peut-on redonner exactement le modèle de l'essai 1 ?

Oui. Chaque modèle est enregistré dans son run MLflow et peut être rechargé avec son identifiant, sans le réentraîner.

### Un camarade peut-il reproduire le travail sur une autre machine ?

Le code, les paramètres et les versions utilisées sont enregistrés, ce qui facilite la reproduction. Un environnement identique reste nécessaire ; Docker permettra de mieux le garantir.
