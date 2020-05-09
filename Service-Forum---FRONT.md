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



Le bilan projet (objectif atteints, partiellement atteint, solution de contournement, etc...)

          -us atteintes front poster ok consulter 
          - pas atteinte raffraichir automatique
          - supprimer ok liker ok disliker ok
          - appli fonctionnelle  /completement  integrée dans l appli générale 
          - objectifs 90 atteint reste raffraichir automatique

- Ce que vous avez mis en place pour assurer la qualité du projet sur l'ensemble des axes vus ensemble, en fonction de la pertinence pour chaque projet. 
                          - une partie front avec communication exemple : le contrat d interface / listing des routes /
                           début de projet localhost ensuite demande de route au back
                           typage
                           documentation api back
                           documentation intégration de composants
                           demander retourner nouveau first(explique pour l utilisateur ce n'était pas cohérent car les nouveaux messages étaient à la fin
                           gestion des droits côté front( icone poubelle que pour les messages de l utilisateur connecté/ liker/disliker que les messages qui ne sont pas les siens)
                   tests automatisés cypress

              Bilan projet:
                  -Difficultés ( deux versions, essayer de passer script sur la nouvelle ça n'a fonctionné, donc nous sommes repartis d'un nouveau projet en essayer au maximum de reprendre les fonctions de la version 1
)   - quel était le problème version 1 =< solutions trouvées
                - diffcultés montée en compétence sur reason react !!!!!!!!!!!!!!!!!!!!!!
                - les enjeux
                - les réussites
                - conclusion











# Service Forum : 
FRONT : DASILVA Elsa - LAPAUW Elise 

BACK : RAMUS Lukas - VANMARCKE Timothée

# Réalisations : 

# Problématiques : 
## Intégration au Front
### 1ère version

### 2ème version




