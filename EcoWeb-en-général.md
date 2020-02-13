
EcoWeb propose une version légèrement modifiée du site par défaut de JBake.

# Manipuler EcoWeb (Basé sur JBake)

## Récupérer le version ecoWeb sur notre gitHub

 * faites un clone du projet (directement de notre repo si vous ne pensez pas modifier les template, ou a partir de votre fork si vous pensez le modifier).

* [JBake](https://jbake.org/download.html) (pensez bien à [mettre à jour votre Path](https://jbake.org/docs/2.6.4/#binary_distribution))
* naviguez dans le dossier de votre clone (souvent __user.hone/git/ecoweb/JBakeSite__)
* lancez la commande ``jbake.bat -b`` (sous Windows) ou ``jbake -b`` (sous Linux)
* le dossier "output" contiendra les fichiers HTML générés.
* vous pouvez visualiser le site 
  * serveur Web intégré
    * en lançant le serveur intégré de jBake via la commande ``jbake -s``
    * naviguant sur __http://localhost:8820/__
  * directement
    * en affichant une des pages HTML généré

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

Ajoutez le lien vers le la page généré dans les pages ou vous voulez faire un lien vers cette nouvelle page. Pour connaitre l'emplacement du fichier HTML qui va être créé cela est très simple c'est l'emplacement du fichier à partir du dossier __content__ (non inclut) avec l’extension de votre fichier remplacé par ".html".
Vous pouvez aussi modifier le fichier template/menu.ftl pour ajouter un "li" pour faire un lien vers votre nouvelle page à partir du menu.

## Livrer le site Web
Une fois que vous avez ajouté vos contenus, vos images,.. il est temps de déployer le site sur un serveur Web.
La première étape est de livrer le site. La commande ``Jbake -b`` (ainsi que ``JBake -s``) va produire un site web à partir des __content__ mélangé avec les __template__. Le résultat produit se trouvera dans le dossier **output**.

Lors de vos modifications il va arrivez que vous créiez un contenu, puis changiez d'avis (ou renommiez le fichier), cependant les commande ``jbake ...`` ne suppriment pas les "anciens fichiers". Pour avoir un livrable bien propre il est recommandé de : 

1. supprimer ce qu'il y a à l'intérieur du dossier __jBakeSite/output__
2. lancer une commande ``jbake -b -s`` (-b : prépare le site, -s lance le mode serveur)
3. Vérifier que votre site correspond bien à ce que vous vouliez.

Si tout est OK, alors vous pouvez déposer sur votre serveur Web le contenu (ce qu'il y a à l'intérieur) du dossier **jBakeSite/output**.

Il vous faudra peut-être ré-démarrer votre serveur web pour que les modification soient prise en compte.