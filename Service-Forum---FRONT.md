# Forum NoSchool - Front

## Bilan Fonctionnel du projet
### User Stories

   - Story 1 : En tant qu’ « utilisateur », je peux poster un message sur un channel.
       
       L'objectif est atteint. En effet un text-area est disponible dans l'interface afin de pouvoir écrire un message               ainsi qu'un bouton envoyer pour le poster.

<img src="https://github.com/NoSchool2K20/3ServiceForum/blob/images/Capture.PNG" height="200" width="150" align="center">

    Voici le résultat après le click au bouton envoyer:

<img src="https://github.com/NoSchool2K20/3ServiceForum/blob/images/Capture1.PNG
" height="200" width="150" align="center">

   - Story 2 : En tant qu’ « utilisateur », je consulter un channel.  L'utilisateur peut se connecter à un channel qui a était préalablement créé.

   Sur cet exemple nous voyons qu'il se connecte au channel POO et peut parcourir tous les messages de ce channel.
   Une entête l'informe du channel et un slider permet de parcourir les messages.

<img src="https://github.com/NoSchool2K20/3ServiceForum/blob/images/Capture2.PNG" height="200" width="150" align="center">


   - Story 3 : En tant qu’ « utilisateur », je vois les nouveaux messages s’afficher sans avoir à rafraîchir l’affichage.

L'implémentation de cette fonctionnalité a été modifiée en accord avec le client. En effet techniquement cela est             assez compliqué, nous avons donc opté pour un bouton raffraîchir qui permet d'actualiser la liste des messages du channel.

<img src="https://github.com/NoSchool2K20/3ServiceForum/blob/images/Capture3.PNG" height="100" width="150" align="center">


   - Story 4 : En tant qu’ « utilisateur », je peux supprimer mes propres messages.

L'utilisateur possède un icon "trash" sur les messages qu'il a posté qui lui permette de le supprimer.

<img src="https://github.com/NoSchool2K20/3ServiceForum/blob/images/Capture4.PNG" height="100" width="250" align="center">


   - Story 5 : En tant qu’ « utilisateur », je peux « approuver » un message d’un autre utilisateur, à l’image d’un like FB, Twitter ou Reddit.

L'utilisateur peut si il le souhaite approuvé un message d'un autre utilisateur. Pour cela un icon "coeur" est présent sur le message. Si il est noir c'est qu'il n'a pas approuvé le message et si il est rouge c'est qu'il l'a approuvé.
Voici un message qui n'a pas encore été approuvé:

<img src="https://github.com/NoSchool2K20/3ServiceForum/blob/images/Capture5.PNG" height="100" width="250" align="center">

Voici le message quand l'utilisateur l'approuve, nous voyons que le nombre "d'approuvements" a augmenté:

<img src="https://github.com/NoSchool2K20/3ServiceForum/blob/images/Capture7.PNG" height="100" width="250" align="center">


   -  Story 6 : En tant qu’ « utilisateur », je peux annuler un de mes « approuver » sur un message d’un autre utilisateur, à l’image d’un like FB, Twitter ou Reddit. A noter qu’il s’agit de supprimer un de mes « approuver » et non de « désapprouver ».

L'utilisateur peut si il le souhaite supprimer un "approuver" d'un des messages qu'il a approuvé. En effet en cliquant de nouveau sur le coeur rouge(car le message a été approuvé par lui), le coeur devient noir et le nombre "d'approuvements" diminue. 

<img src="https://github.com/NoSchool2K20/3ServiceForum/blob/images/Capture5.PNG" height="100" width="250" align="center">


### Conclusion du bilan fonctionnel

L'application est fonctionnelle et s'intègre au projet principal en tant que composant de cette forme:

                   ****<Forum titleCours={channel} user={token}/>****

L'objectif est donc pour nous atteint à 90%. Nous avons dû trouver une solution de contournement pour une seule user story.

## Qualité du projet
### Pilotage et communication

Afin d'être productif et organisé nous avons différencié la partie front et back de la partie Forum.
Nous avons donc défini ensemble le typage de l'élément essentiel qui est le message ainsi que les différentes routes qui allaient être nécessaires.
Nos collègues back ont pu ainsi définir un [contrat d'interface](https://github.com/NoSchool2K20/3ServiceForum_Back#routes-de-lapi) que nous avons intégré dans la partie front.
Nous avons démarré la partie front en utilisant le back en localhost, dans l'attente de l'adresse serveur qui hébergerait la partie back.
Tout au long du développement, nous nous sommes aperçus que les messages nous venaient dans l'ordre des plus anciens aux plus récents. Cela nous a semblé, en terme d'expérience utilisateur, peu confortable car il fallait défiler jusqu'au dernier message pour pouvoir voir les plus récents. Nous avons donc demandé à nos collègues de modifier le résultat de la requête afin que les messages soient triés des plus récents aux plus anciens.

### Gestion des droits

Nous voyons que seul l'utilisateur qui a posté un message peut le supprimer.
Seuls les messages qu'un utilisateur n'a pas posté pourront être approuvés ou désapprouvés.


### Tests Cypress

Cypress est un framework de test automatisé permettant de reproduire des scénarii utilisateur afin de vérifier l'application fonctionne correctement, et permet d'éviter les non regressions lors du développement. Il exécute de manière automatisée diverses actions et valide les comportements attendus. 

Dans notre implémentation, nous avons simulé un parcours utilisateur classique, validant les user stories réalisées.
1. Poster un message contenant "Test Message Cypress"
2. Vérifier que ce message est bien ajouté à la liste des messages
3. liker un commentaire d'un autre utilisateur
4. Vérifier que le nombre de like a bien augmenté
5. supprimer le like sur ce commentaire
6. Vérifier que le nombre de like a diminué
7. Supprimer le message posté préédemment
8. Vérifier qu'il n'apparait plus

Exécution du scénario : 

<img src="https://github.com/NoSchool2K20/3ServiceForum/blob/images/testcypress.PNG" height="300" align="center">


### Liens utiles

Vous trouverez [ici](https://github.com/NoSchool2K20/3ServiceForum_Back/wiki) toute la documentation de la partie back.

Vous trouverez [ici](https://github.com/NoSchool2K20/3ServiceForum#int%C3%A9gration-du-projet-en-forme-de-composant) la documentation intégration de composants du front

 
## Bilan projet
### Enjeux

La partie Front de ce forum est son interface. Nous nous devions de respecter les demandes fonctionnelles autant que de fournir à l'utilisateur une bonne ergonomie et un confort d'utilisation. 

### Difficultés
La principale difficulté de ce projet a été la montée en compétences sur le langage ReasonReact.

Nous avions dans un premier temps créer une première version du Front qui utilisait une dépendance dépréciée (JSX 2). Tout fonctionnait en local, mais la partie Front (groupe 2) ne pouvait l'intégrer car ils utilisaient JSX 3 (ces deux versions sont incompatibles). Après de nombreuses recherches nous avons trouvé un script qui potentiellement aurait pu faire la montée de version de 2 à 3. Malheureusement ceci n'a pas fonctionné, les erreurs étaient nombreuses et chaque résolution en entrainait d'autres. Nous nous sommes donc résolues à partir d'un nouveau projet -en JSX 3- en essayant de reprendre au maximum les fonctions de la version 1.

### Réussites
Chaque user story fonctionnelle fut une étape de plus dans notre réussite. 
Mais notre principale réussite à été l'adaptabilité. En effet, face au challenge de l'intégration et de la montée de version sur JSX, nous avons su nous adapter et produire une application compatible et fonctionnelle.

## Conclusion 

Nous ne partions pas très sereines sur ce projet. Notre peur du langage a été un frein pour son bon déroulement.
Nous avons néanmoins persévéré et avons pu aboutir à une réalisation dont nous sommes très satisfaites.
Notre composant est à ce jour intégré à l'application et est fonctionnel














