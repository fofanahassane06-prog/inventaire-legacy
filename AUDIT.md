\# Audit du dépôt inventaire-legacy



\## Anomalies constatées



| Défaut constaté | Localisation | Pourquoi c'est un problème | Correction proposée |

|---|---|---|---|

| Fichier sensible versionné | .env | Risque de divulgation des identifiants | Supprimer le fichier de tout l'historique Git |

| Fichier compilé versionné | target/Panier.class | Encombre inutilement le dépôt | Retirer du suivi Git et ajouter une règle dans .gitignore |

| Fichier de sauvegarde | src/Panier.java.bak | Fichier inutile au fonctionnement du projet | Supprimer le fichier et ignorer les fichiers .bak |

| Messages de commit imprécis | Historique Git : fix 2, final VRAI, modifs | Difficulté à comprendre les modifications réalisées | Utiliser Conventional Commits pour les prochains commits |

| Double identité | Marc Durand et m.durand | Difficulté à identifier les contributions | Utiliser un fichier .mailmap |

| Branche potentiellement abandonnée | test-marc | Contient un commit non fusionné | Examiner son contenu avant toute suppression |

| Conflit potentiel | Branches arrondi et nouvelle-tva | Les deux branches modifient la même ligne de Panier.java | Analyser les modifications et justifier la fusion |

| README absent | Racine du dépôt | Aucune présentation du projet ni instruction de lancement | Créer README.md |

| CONTRIBUTING absent | Racine du dépôt | Absence de règles de collaboration | Définir les conventions de contribution |

| Licence absente | Racine du dépôt | Conditions de réutilisation non précisées | Ajouter un fichier LICENSE |

| Gitignore absent | Racine du dépôt | Les fichiers inutiles ou sensibles peuvent être versionnés | Créer .gitignore |

| Absence de tag | Historique Git | Aucune version du projet identifiée | Créer un tag annoté v1.0.0 lors de la livraison |



\## Gestion du fichier sensible



Si le dépôt avait déjà été publié, il aurait fallu révoquer

le secret, le remplacer, nettoyer l'historique et demander

aux collaborateurs de cloner à nouveau le dépôt.



\## Question métier



Faut-il conserver l'arrondi à deux décimales tout en

appliquant le nouveau taux de TVA de 5,5 % ?

