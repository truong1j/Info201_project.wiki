#
# This is a Shiny web application. You can run the application by clicking
# the 'Run App' button above.
#
# Find out more about building applications with Shiny here:
#
#    http://shiny.rstudio.com/

library(shiny)
library(dplyr)
library(ggplot2)
library(data.table)
library(tidyr)  
potential_data <- read.csv("dataset/united-states-renewable-energy-technical-potential-1.csv", 
                           header = TRUE,
                           stringsAsFactors = FALSE)
annual_generation <- read.csv("dataset/annual_generation_state.csv",
                              header = TRUE,
                              stringsAsFactors = FALSE)

annual_generation$generation <- as.numeric(gsub(",", "", annual_generation$GENERATION..Megawatthours.))



# Define UI for application that draws a histogram
ui <- fluidPage(
   
   # Application title
   titlePanel("Comparision across current and potential energy production"),
   sidebarLayout(
   selectInput(
     "radio_energy",
     "Types of energy",
     choices = colnames(all_potential)),
   hr()
   
   ),
   mainPanel(
      # Show a plot of the generated distribution
         plotOutput("my_id")
   )
)


# Define server logic required to draw a histogram
server <- function(input, output) {

  
   output$my_id <- renderPlot({
     all_current <- annual_generation %>%
       filter(YEAR == "2018" &
                ENERGY.SOURCE %in% c("Wind", "Hydroelectric Conventional", "Solar Thermal and Photovoltaic") )
     
     all_potential <- potential_data %>%
       select(onshoreWind_GWh, hydropower_GWh, EGSGeothermal_GWh)
     
     #rename the column
     setnames(all_potential, old=c("onshoreWind_GWh","hydropower_GWh", "EGSGeothermal_GWh"),
              new=c("Wind", "Hydroelectric Conventional", "Solar Thermal and Photovoltaic"))
     
     #sum potential across three energy resources
     sum_potential <- all_potential %>%
       summarize(sum_wind = sum(Wind, na.rm = TRUE),
                 sum_hydro = sum(`Hydroelectric Conventional`, na.rm = TRUE),
                 sum_solar = sum(`Solar Thermal and Photovoltaic`, na.rm = TRUE)) %>%
       select(sum_wind, sum_hydro, sum_solar)
     rownames(sum_potential)[rownames(sum_potential) == "1"] = "generation"
     
     #sum current across three energy resources
     sum_current <- all_current %>%
       filter(ENERGY.SOURCE == "Wind" | ENERGY.SOURCE == "Hydroelectric Conventional" |
                ENERGY.SOURCE == "Solar Thermal and Photovoltaic") %>% 
       group_by(ENERGY.SOURCE) %>% 
       summarise(sum = sum(generation, na.rm = TRUE))
    
       ggplot(sum_current) +
         geom_col(
           mapping = aes(x = ENERGY.SOURCE, y = sum)
         )
   })
}


# Run the application 
shinyApp(ui = ui, server = server)

