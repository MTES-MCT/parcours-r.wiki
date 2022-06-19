Pour disposer d'une configuration R sur un PC du ministère, il recommandé de suivre les étapes suivantes :
- installer le langage et le logiciel R, 
- installer RStudio, l'environnement d'utilisation de R, 
- paramétrer le proxy et l'encodage, 
- installer les packages les plus courants,   
- enjoy ! 🚀 

# Installation de R 
![Rlogo](https://www.r-project.org/Rlogo.png)  
R est à la fois un logiciel dédié aux datasciences et un langage de programmation.  
Pour une installation sous Windows, rendez-vous sur cette page : http://cran.r-project.org/bin/windows/base/ et suivez le premier lien pour télécharger l'exécutable d’installation.  
Lancez le ensuite avec la configuration par défaut proposée. 

# Installation de RStudio 
![Rstudio_logo](https://user-images.githubusercontent.com/37416795/156412817-cacc1497-535c-48ac-b5bd-be9f0214207d.png)  

RStudio est un environnement d'utilisation du logiciel R. On appelle cela une IDE pour Integrated Development Environment. 
Il propose un ensemble d’outils et une interface graphique qui facilitent l’utilisation de R, par exemple l’écriture d’un code, son exécution, son débogage, ou encore la visualisation des résultats.  
L'utilisation de RStudio est particulièrement recommandée pour favoriser le partage et la reproductibilité des projets. Également, plusieurs langages de programmation, comme le SQL ou Python sont exécutables depuis cet environnement. 

RStudio est téléchargeable depuis https://www.rstudio.com/products/rstudio/download/#download.  
Choisissez la dernière version stable de RStudio Desktop (version open source et individuelle du produit) et suivez les instructions du programme d’installation.

# Personnaliser la configuration de RStudio
## Configuration du proxy
Pour accéder aux ressources web avec R, comme les packages, les fonds de carte, il est nécessaire de lui déclarer le proxy à travers lequel nos PC accèdent à internet. Pour cela, deux manière de faire : 

1. Ouvrir RStudio et naviguez dans le menu Tools -> Global Options / Packages : cliquez sur "Use Internet Explorer library/proxy for HTTP".  
![image](https://user-images.githubusercontent.com/37416795/156395061-824c7aca-3a45-4ce5-b3dc-2d26730527a1.png)

2. Si des problèmes d'accès web persistent, créer un fichier texte appelé .Renviron à mettre dans le répertoire de travail par défaut de RStudio, avec les informations ci-dessous. Pour ce faire, vous pouvez utiliser la commande `usethis::edit_r_environ()` après avoir installé le package `{usethis}` via `install.packages("usethis")`.
```
http_proxy=URL_du_proxy
https_proxy=URL_du_proxy
```
Pour obtenir l'url de votre proxy, utiliser la commande

```
curl::ie_get_proxy_for_url()
```
### Package utile `configproxyr`

Ce package package permet de passer d'un environnement de travail avec ou sans proxy (en télétravail par exemple).
https://gitlab.com/dreal-datalab/configproxyr/

#### Installation

``` r
# install.packages("remotes")
remotes::install_gitlab("dreal-datalab/configproxyr")
```

#### Usage

`{configproxyr}` contient les fonctions suivantes :

-   `check_proxy()` vous informe de la configuration de votre proxy dans
    les fichiers `.Renviron`, `.gitconfig` et `.ssh/config`.

-   `activate_proxy()` active le proxy dans les fichiers `.Renviron`,
    `.gitconfig` et `.ssh/config`.

-   `deactivate_proxy()` désactive le proxy dans les fichiers
    `.Renviron`, `.gitconfig` et `.ssh/config`.

-   `explain_proxy()` explique les étapes de configuration du proxy



## Personnaliser l'encodage
Afin de pouvoir aisément partager des scripts avec d’autres personnes utilisant des systèmes d’exploitation différents du vôtre (sans avoir de problèmes, par exemple, avec les accents et autres caractères spéciaux), il est recommandé de demander à RStudio d’encoder les scripts par défaut en UTF-8 (encodage universel) : Tools > Global Options > Code > Saving > Default text encoding et choisir UTF-8. 


# Installer les packages les plus courants 
Comme beaucoup de logiciels open source, R est modulaire. C'est à dire qu'on peut augmenter ses fonctionnalités en installant de nouvelles bibliothèques de fonctions, autrement dénommées packages.
Nulle question ici pour l'instant de tenir une liste des packages les plus utilisés au ministère.
Nous indiquerons juste qu'installer les packages du tidyverse et la librairie {sf} spécifiques pour les objets géographiques est incontournable. 
```r
install.packages("tidyverse") 
install.packages("sf")
``` 
Une liste de packages spécifiques aux francophones est tenue à jour ici : 
https://frrrenchies.github.io/frrrenchies/

Un manière d'installer rapidement de nombreux packages de base est d'en installer quelques-uns qui présentent de nombreuses dépendances, comme [{propre.rpls}](https://rdes_dreal.gitlab.io/propre.rpls/index.html), qui fournira un environnement complet pour le traitement de données statistiques et leur valorisation au format HTML :

```r
# install.packages("remotes")
remotes::install_gitlab("rdes_dreal/propre.rpls")
```

# Mettre à jour R

Pour mettre à jour R sous Windows, la procédure la plus simple est d'utiliser [le package {installR}](http://talgalili.github.io/installr/index.html) qui permet d'automatiser l'ensemble de la mise à jour.

# Crédits :  
- [Joseph Larmarange](https://larmarange.github.io/analyse-R/installation-de-R-et-RStudio.html)  
- [Claire Della Vedova](https://delladata.fr/installer-logiciel-r-environnement-r-studio/)  
- [Anton Perdoncin](https://quanti.hypotheses.org/1813)