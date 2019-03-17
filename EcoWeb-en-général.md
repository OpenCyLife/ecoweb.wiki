
EcoWeb propose une version légèrement modifiée du site par défaut de JBake.

# Manipuler EcoWeb (Basé sur JBake)

## Récupérer le version ecoWeb sur notre gitHub

 * faites un clone du projet (directement de notre repo si vous ne pensez pas modifier les template, ou a partir de votre fork si vous pensez le modifier).

* installez JBake (pensez bien à mettre à jour votre PATH)
* naviguez dans le dossier de cotre clone (souvent user.hone/git/ecoweb/JBakeSite)
* lancez la commande jbake.bat -b (sous Windows) ou jbake -b (sous Linux)
* le dossier "output" contient les fichier HTML généré.
* vous pouvez visualiser le site 
  * en lançant le serveur intégré de jBake via la commande jbake -serveur
  * naviguant sur http://localhost:8820/
  

## Ajouter du contenu
* déplacez-vous dans le dossier cloné (souvent user.hone/git/ecoweb/JBakeSite)
* aller dans le dossier __content__

### Ajouter un projet
* aller dans le dossier __projects__
* copier/coller un fichier existant
* éditez-le
* modifiez le ``title`` dans les **meta-données**
* modifiez l’emplacement de l'image (ou supprimez la ligne pour avoir une image par défaut)

### Créer une nouvelle page
Le fichier peut être créé n'importe où dans le dossier __content__ (ou ses sous-dossiers).
Le fichier sera créer comme une page s'il possède en entête : ``type=page``.
Pensez à bien choisir l'extension en fonction du contenu de votre fichier (.html pour un fichier HTML, .md pour un fichier MarkDown,....)
Ajouter le lien vers le la page généré dans les pages ou vous voulez faire un lien vers cette nouvelle page. Pour connaitre l'emplacement du fichier HTML qui va être créé cela est très simple c'est l'emplacement du fichier à parti de dossier __content-- (non inclut) avec l’extension de votre fichier remplacé par ".html".