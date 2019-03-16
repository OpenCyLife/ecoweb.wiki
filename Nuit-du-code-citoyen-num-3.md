# La nuit du code citoyen Session 3

## Le besoin

Refaire le site en ayant une approche d'éco-conception

## A quoi ressemblera le site ? 
* Une page principale avec les infos générales
  * présentation structure
  * présentation des pôles
  * page partenaires
* Quelques pages secondaires
* Éventuellement quelques pages dynamiques mais qui change rarement (3-4 fois par mois)
  * liste des projets
  * base documentaire


## Les réflexions
### Initial 

TO Be done


### Le backend
Après de longues recherche sur le web et de très très nombreuse propositions de "CMS" et autre "CMS Light" on décide de tester

#### npm Node pour interpréter du Markdown

TO Be done

#### Apache Sling
Semble assez light et très flexible. Après le classique "hello world" et quelques tests, ça parait un peu trop "flexible".
Mais surtout on espérait une solution "orienté fichier" et Sling propose plutôt une solution orienté "nœud". Les données peuvent effectivement être stockées en local, mais dans un format "non lisible".
Ce la oblige à passer par un backend, qu'il faut créer et cela parait une peu lourd, surtout le très faible besoin de customisation.


#### JBake
Un outils de génération statique de site à partir de : 
* fichiers de données (en html, Markdown asciDoc)
* template (avec moteur de template en FreeMarker, Groovy, Groovy-mte, thymeleaf ou jade).

Il y a des "site par défaut", on décide de partir sur un "freeMarker" car aucun autre moteur de template n'est déjà maîtrise par les membres de l'équipes.

## Go go go !!! 

* Ludovic s'occupe du Front
* Romain de l'installation d'un Linux sur une machine de récupération
* Julien et Jérémie galère sur identifier un outils de Front
* Marc sur le contenu

## Du bleu ?
Après recherche le bleu n'est pas du tout une couleur éco-énergétique !