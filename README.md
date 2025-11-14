# Dashboard Pêche Sénégal - R Shiny

Application R Shiny pour visualiser les données de pêche au Sénégal.  
Elle se connecte à l’API Laravel (https://github.com/bayecheikh/dashboard-peche-api.git) pour afficher graphiques et cartes interactives.

---

## **Prérequis**

- [R](https://cran.r-project.org/) >= 4.x  
- [RStudio](https://www.rstudio.com/)  
- Packages R :
install.packages(c("shiny", "shinydashboard", "httr", "jsonlite", "dplyr", "ggplot2", "leaflet", "htmltools"))

Installation

Cloner le dépôt
git clone https://github.com/bayecheikh/dashboard-peche.git
cd dashboard-peche
Ouvrir RStudio et charger le projet app.R.

Modifier l’URL de l’API si nécessaire dans app.R :
api_url <- "http://localhost:8000/api/peche"

Assurez-vous que l’API Laravel est lancée et accessible.
L’API Laravel est disponible ici : https://github.com/bayecheikh/dashboard-peche-api.git

Lancer l’application
Dans RStudio :
shiny::runApp("app.R")

Ou simplement cliquer sur Run App dans RStudio.

L’application s’ouvrira dans votre navigateur à l’adresse http://127.0.0.1:xxxx.

Fonctionnalités
Graphique des quantités totales par région (toutes espèces confondues).

Carte interactive avec cercles proportionnels à la quantité totale.

Tooltip par région listant les espèces et quantités.

Filtres pour sélectionner une région ou une espèce spécifique.

Notes
L’application doit se connecter à l’API Laravel pour récupérer les données.

Les filtres "All" permettent de voir toutes les données.

Le rayon des cercles sur la carte est proportionnel à la quantité totale par région.