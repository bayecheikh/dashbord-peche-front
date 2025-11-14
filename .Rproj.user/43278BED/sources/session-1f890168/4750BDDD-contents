library(shiny)
library(shinydashboard)
library(httr)
library(jsonlite)
library(dplyr)
library(ggplot2)
library(leaflet)
library(htmltools)

# URL de ton API Laravel
api_url <- "http://localhost:8000/api/peche"

ui <- dashboardPage(
  dashboardHeader(title = "Dashboard Pêche Sénégal"),
  
  dashboardSidebar(
    selectInput("region", "Choisir une région :", choices = NULL),
    selectInput("espece", "Choisir une espèce :", choices = NULL)
  ),
  
  dashboardBody(
    fluidRow(
      box(
        title = "Quantité totale par région",
        plotOutput("plot"),
        width = 6, status = "primary", solidHeader = TRUE
      ),
      box(
        title = "Carte des sites de pêche",
        leafletOutput("map"),
        width = 6, status = "success", solidHeader = TRUE
      )
    )
  )
)

server <- function(input, output, session){
  
  # Charger les données depuis l'API
  res <- GET(api_url)
  peche <- fromJSON(content(res, "text", encoding = "UTF-8"))
  peche <- as.data.frame(peche, stringsAsFactors = FALSE)
  
  # Correction des types
  peche$quantite <- as.numeric(peche$quantite)
  peche$lat <- as.numeric(peche$lat)
  peche$lng <- as.numeric(peche$lng)
  peche$espece <- as.character(peche$espece)
  peche$region <- as.character(peche$region)
  
  # Mettre à jour les filtres avec option "All" par défaut
  updateSelectInput(session, "region", choices = c("All", unique(peche$region)), selected = "All")
  updateSelectInput(session, "espece", choices = c("All", unique(peche$espece)), selected = "All")
  
  # ------------------ Graphique ------------------
  output$plot <- renderPlot({
    df <- peche
    
    # Filtrer selon la région et l'espèce sélectionnées
    if(!is.null(input$region) && input$region != "All") {
      df <- df %>% filter(region == input$region)
    }
    if(!is.null(input$espece) && input$espece != "All") {
      df <- df %>% filter(espece == input$espece)
    }
    
    if(nrow(df) == 0) return(NULL)
    
    # Regrouper par région pour la somme des quantités
    df_grouped <- df %>%
      group_by(region) %>%
      summarise(total_quantite = sum(quantite), .groups = "drop")
    
    ggplot(df_grouped, aes(x = region, y = total_quantite, fill = region)) +
      geom_bar(stat = "identity") +
      theme_minimal() +
      ggtitle("Quantité totale par région") +
      ylab("Quantité totale") +
      xlab("Région") +
      theme(legend.position = "none")
  })
  
  # ------------------ Carte Leaflet ------------------
  output$map <- renderLeaflet({
    df <- peche
    if(!is.null(input$region) && input$region != "All") {
      df <- df %>% filter(region == input$region)
    }
    
    # Grouper par région pour le tooltip
    df_tooltip <- df %>%
      group_by(region, lat, lng) %>%
      summarise(
        species_info = paste0("<li>", espece, ": ", quantite, "</li>", collapse = ""),
        total_quantite = sum(quantite),
        .groups = "drop"
      )
    
    # Créer le tooltip HTML
    df_tooltip$label <- paste0(
      "<b>", df_tooltip$region, "</b><br><ul>", df_tooltip$species_info, "</ul>"
    )
    
    leaflet(df_tooltip) %>%
      addTiles() %>%
      addCircleMarkers(
        lng = ~lng, lat = ~lat,
        radius = ~total_quantite/50, # taille proportionnelle à la somme des quantités
        color = "blue",
        fillOpacity = 0.6,
        label = ~HTML(label)
      )
  })
}

shinyApp(ui = ui, server = server)
