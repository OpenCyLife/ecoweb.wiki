# Objectif
Avoir un site sur le Web est souvent une nécessite. Les développeurs/fournisseurs de sites on pris l'habitude de systématiquement proposer un site utilisant des technologies "dynamiques" même lorsque cela n'est pas nécessaire.

## Et alors, c'est le problème des developpeur ? 
Certes, se sont des détails "techniques" qui ne concerne pas vraiment les utilisateurs du site, ni les clients commandant un site. Cependant ces choix ont un impact écologique, en effet ce type de site consomme des ressources techniques (CPU/Mémoire) donc du courant et ont donc une emprunte écologique plus importante que nécessaire.
En utilisant d'autres techniques le même site peu avoir une emprunte plus faible.

## Ok on peut faire un site Bio mais on aura un site "moins biens" ...
Pas forcément, les principes des sites dynamiques est le suivant : 
1. navigateur Web 
1. Serveur Web 
1. **Technologie de génération de la page**
   1. se connecte à la base de données
   1. extrait des informations
   1. traite ces informations
1. Création d'une page HTML (avec du CSS et du JavaScript éventuellement)
1. navigateur affiche la page.

Il s'agit d'un cycle, l’utilisateur clique sur un lien/bouton et on recommence le cycle.

De nombreuse page de votre site n'ont absolument pas besoin d'être généré dynamiquement à chaque requête utilisateur.
C'est même le cas pour la très grande majorité des pages sur un site "vitrine".

Une des approche est de générer le site une seul fois, puis de le mettre sur un serveur et tout le monde consulte alors un site statique.
Avec cette approche vous pouvez néanmoins modifier votre site lorsqu'il y a du changement (nouveaux membres dans l'équipe, nouvelle méthode de contacts, ...).

Vous pouvez donc avoir exactement le même site avec un site "pré-généré" et un site dynamiquement générée, le résultat finale pouvant être le même, si la page HTML renvoyée au navigateur est la même.

## D'accord, on peut avoir le même site mais avec une technique différentes, mais en quoi ça concerne les clients commandant le site ?
Indépendamment du coups énergétique ces technologies dynamiques ont une certaines complexité de mise en œuvre. Cela vous "oblige" à passer par des fournisseurs couteux (car complexe) et rend beaucoup plus difficile pour vous d'avoir un hébergement autonome.

Avec un site pré-générés, vous pouvez demander à votre intégrateur d'apporter des modifications, il vous livre "le site" sous forme de fichiers et vous pouvez beaucoup plus facilement l'héberger vous même.
En général la livraison du site par votre fournisseur est souvent lié à la occasion d'un serveur (ou d'un service mutualisé de fournisseur de site), ce qu'on appelle globalement **l'hébergement** du site).

Pour un serveur web "statique" renvoyer une page déjà généré demande très peu d’effort, donc très peu de ressources (CPU/mémoire) donc moins d'énergie. Ce coups est de toutes façon présent pour un site dynamique.

Il est même possible d'héberger le site sur des micro ordinateur tel que Raspberry ou des Odroid.

## C'est tout pour produire un site Eco-conçu ?
Pas tout à fait, la partie des coups sur le serveur n'est qu'une partie de la réflexion. Une fois la page HTML renvoyée au navigateur par le serveur, il faut que la navigateur l’interprète. Le navigateur va interpréter le HTML, le CSS et le JavaScript.
Il faut aussi penser à faire des pages légères. Moins de travail pour le navigateur implique moins de CPU et mémoire sur chaque ordinateur des visiteurs.
Cela va permettre à vos visiteurs de visualiser votre site même sur un ordinateur qui ne sera pas ultra performant.
Il faut aussi pensez au images, les alléger, les utiliser avec parcimonie.

## Du serveur léger, du client léger et le tour est joué ? 
Oui, mais il y a en plus un petit bonus ! Il y a aussi un coups pour transporter la page HTML entre le serveur et le navigateur, avec des pages plus light, il y aura moins de volume à transporter, donc moins de travail pour tous les équipements réseaux entre le serveur et l'ordinateur du visiteur.

Il est aussi très courant de gérer des "caches", donc de proposer au navigateur de conserver une copie de certains fichiers (images, fichier CSS, ...). Avec un site pré-généré et une configuration adéquate, votre visiteur est susceptible de revenir sur votre site avec quasiment **aucun** échange de fichiers avec le serveur. En effet votre navigateur sait déjà demander au serveur si un fichier a changé, si le serveur lui répond "non" et que votre navigateur l'a encore en cache, votre navigateur pourra se contenter de vous afficher la page qu'il a déjà "télécharger" quelques jours auparavant.

Comme nous sommes dans les bonus, autant parler de la chantilly sur la cerise : pour "optimiser" le Web il est courant qu'il y ai des équipements sur le réseau qui conserve eux aussi des caches des ressources qui passent par eux. Avec un peu de chance un de vos "voisins" à déjà consulter cette page, et si elle n'a pas changée depuis sa visite, le chemin sur le réseaux pour récupérer le contenu sera plus court, même si **vous** n'avez jamais consulter cette page sur votre ordinateur.

Tout cela coutera moins chère en CPU/Mémoire pour tous ces équipements et en plus cela pourrait diminuer la nécessite de créer de nouveaux tuyaux plus gros. Ou bien éviter qu'il y ai des "prioritaires" dans les tuyaux qui deviennent trop petit.

## En faisant juste un site "éco-conçu" je peux avoir un impacte sur **toutes** la toile ? 
**Oui** 