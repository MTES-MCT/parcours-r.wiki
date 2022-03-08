
# Utilisation de `{savoirfR}`

Le packages `{savoirfR}` a été développé et est maintenu par le groupe des référents R du ministère.  
Il comprend à l'heure actuelle les exercices de trois modules de formation du parcours-r : 
- module 1 : « Socle : Premier programme en R », 
- module 2 : « Socle : Préparation des données »,
- module 5 : « Datavisualisation : produire des graphiques, des cartes et des tableaux ».

Il permet aux stagiaires de créer un projet RStudio dans lequel ils retrouveront les exercices présentés dans le support de cours, avec les données, les énoncés et les corrections directement accessibles.

L'utilisation de ce package est documentée ici : 
https://mtes-mct.github.io/savoirfR/index.html

# Utilisation du SSP Cloud

Lors de formations présentielles, à l'aide de postes différents de ceux utilisés au quotidien par les stagiaires, la préparation de la formation peut rapidement tourner au casse-tête. La mise à niveau des postes de formation est une activité fort peu réjouissante et qui a peu d'intérêt pour le stagiaire s'il doit mettre à niveau seul son poste une fois de retour de formation. 

Une solution qui évite de configurer chaque machine est proposée par la plateforme d'expérimentations en datasciences de l'INSEE.
Le stagiaire passe par un navigateur web pour se connecter à la plateforme et peut très facilement y déployer une instance RStudio, adaptée au module de formation suivi. 
Cette solution a également l'avantage d'offrir aux stagiaires un environnement de travail confortable, disposant d'une importante puissance de calcul et de suffisamment de RAM. 

Voici le mode opératoire à l'attention des formateurs.

## Dès la programmation de la formation

Il est utile d'informer les administrateurs de la plateforme des dates de nos formations réalisées sur le SSP Cloud.
Cela leur permet d'anticiper ou de décaler d'éventuelles maintenance qui perturberaient son déroulement.
Cela assure en outre les formateurs d'une meilleure réactivité en cas de nécessité.

Cette information peut être réalisée via le salon dédié au [SSP Cloud](https://www.tchap.gouv.fr/#/room/#SSPCloudXDpAw6v:agent.finances.tchap.gouv.fr) de Tchap.


## Dès la liste des stagiaires connue

Demander aux stagiaires de se créer un compte sur : https://datalab.sspcloud.fr/home, en cliquant sur connexion en haut à droite.
![image](https://user-images.githubusercontent.com/37416795/156423391-ef88d491-7363-429c-8569-339f7b22f62b.png)

Toutes les adresses en gouv.fr sont automatiquement acceptées. 
D'autres motifs d'adresse e-mail d'institutions publiques le sont également.
Des demandes de créations de compte pour des stagiaires dont l'adresse ne serait pas reconnue automatiquement peuvent être effectuées via le [canal Tchap](https://www.tchap.gouv.fr/#/room/#SSPCloudXDpAw6v:agent.finances.tchap.gouv.fr) par le formateur, soit par message privé aux administrateurs du canal, soit en demandant la reconnaissance d'un nouveau motif d'adresse e-mail.

## Prendre en main la plateforme
Dans le menu en haut à droite, ouvrir l'onglet formation et rechercher le cartouche Parcours R
![ongletFormationSSP](https://user-images.githubusercontent.com/37416795/156425224-2a89af51-18c1-492e-8e56-d362cb8b5053.png)
Cette page est directement accessible via l'URL https://www.sspcloud.fr/formation?search=&path=%5B%22Parcours%20R%22%5D

Choisir la formation correspondante et cliquer sur 'lire' pour accéder à la dernière version du support de formation officiel, 


## A la fin de la formation

- Les stagiaires peuvent exporter leurs travaux depuis Rstudio :  
![image](https://user-images.githubusercontent.com/37416795/157263926-0826dc57-ad35-4416-959c-2cdf182be7f3.png)


- Il est demandé de supprimer les services lorsque la formation est terminée. **Ne le faites pas avant la fin de la formation, vos travaux seraient perdus**


# Contribuer au maintien et à la mise à jours des supports
Les supports de formation du parcours-r sont élaborés et partagés grâce à la forge github. Pour intervenir sur cette plateforme, il vous est nécessaire de créer un compte.

## Ouvrir un ticket
Après vous être connecté.e, vous pouvez signaler un passage à mettre à jour en ouvrant un ticket (=issue) dans le projet du module concerné. Il vous est demandé y d'exposer le problème et pourquoi pas de proposer une solution.  

![image](https://user-images.githubusercontent.com/37416795/157265720-fd9c2175-6db6-4eb5-bb95-32c731936daa.png)


Le groupe de référents R procédera à la mise à jour et le support sera automatiquement mis à jour lorsque les corrections auront été versées sur la branche principale (main).


## Proposer une rédaction via une demande de fusion (merge request ou MR)

### A partir d'un support 
Les formateurs qui ont complétement adapté le support pour leur propres besoins peuvent préférer signaler leurs modifications en une seule opération. 
Pour cela, il faut déposer votre book corrigé sur votre espace github personnel et effectuer une demande de fusion vers le repo officiel du module sur le compte github MTES-MCT.
TODO : pousser son code sur github
TODO : demander une fusion d'un repertoire vers un autre

### Modifier les Rmd grâce à l'édition en ligne

## Contribuer à la rédaction et à la mise à jour des supports en devenant membre du G2R.
Si vous le souhaitez, le G2R recrute.