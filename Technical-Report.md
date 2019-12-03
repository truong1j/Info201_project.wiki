# Info201 Project Report
## Green with Envy: Are We Meeting Our Renewable Potential?
Code Name: Info201_project

##### Vicky Liu (yunshl2@uw.edu)

##### Madeline Harp (madharp@uw.edu)

##### Jenna Truong (truong1j@uw.edu)

##### Daniel Kim (ddk22@uw.edu)

Info-201: Technical Foundations of Informatics\
The Information School\
University of Washington\
Autumn 2019


### 1.0 Introduction
#### 1.1 Problem Situation

"Wind turbines, solar panels and electric vehicles are spreading far more quickly around the world than many experts had predicted. But this rapid growth in clean energy isn’t yet fast enough to slash humanity’s greenhouse gas emissions and get global warming under control" (New York Times). Washington is said to be one of the nation’s largest producers of renewable energy and we hope to analyze the production potential and actual generation of green energy across the United States. Within green energy production, we find that there are many stakeholders including but not limited to energy companies, energy consumers (residential, commercial, industrial, and transportation sectors), and environmentalists, to mention a few. A piece of policy that touches on the topic of green energy is Washington state passing law requiring 100% clean energy by 2045. Beyond this law, the country has seen a rise in interest in other legislation such as the Green New Deal, which has become a point of campaign for Democratic candidates leading up to the 2020 election. 

#### 1.2 What is the problem?

There are ample areas for improvement in terms of energy efficiency, one of which is utilizing renewable energy production across the United States that are not being used to their full potential. We will find which states are using fully reaching their potential and which states are not by comparing their current production to the potentiality of their production.  

#### 1.3 Why does it matter?

If Washington is able to improve upon their energy usage and production, the state should consider viable options to optimize and enhance the current state of their energy production. The state of Washington has already taken strides in the right directions. For instance, a legislation was passed last spring that outlined the state’s plan to mandate carbon-free sourced energy. Though this expedites the process of reaching a clean sourced energy grid, is there room for more?

#### 1.4 How it will be addressed?
We will be creating data visualizations to show the variance in production and potential of reusable energy, hopefully creating a sense of a need to mobilize and fight for greener energy in Washington as well as other states. We will also provide an outline or discussion describing our findings and what steps can be taken to maximize green energy production. We will be utilizing maps and histograms to display data. These visualizations are intended for everyone, from your average energy consumer to a CEO of a corporation. 


### 2.0 Research Questions
How does Washington compare to other states in terms of renewable energy production and production potential?

### 3.0 Possible Datasets
What we have:
Our first dataset is from data.world, and called United States Renewable Energy Technical Potential, created by the U.S. Department of Energy. The data set consists of 51 rows and 31 columns which give information about the generation potential of various renewable energy sources by state. The data sets were created to show how much renewable energy a state could produce, by splitting it into the different types of renewable energy. The weakness of the dataset is that it likely doesn't account for changes in the infrastructure of a state, for instance if you build more skyscrapers you can impact the solar potential of an area, meaning the dataset is not likely to be accurate in a couple of years when you account for development. A strength of the dataset is that it incorporates information Diverse Geographies by separating data by state, however it could be separated by a smaller scale like county and provide even more accountability for diverse geographies within states. For instance, Washington state has one of the most diverse topographies in America, which could greatly impact energy production source. 

[United-states-renewable-energy-technical-potential-1.csv](https://data.world/us-doe-gov/6a295b3b-31ff-440f-acef-f4f91760ff27/workspace/file?filename=united-states-renewable-energy-technical-potential-1.csv)

Our second data set outlines the energy production of the United States (by state) over the course of the last twenty years. There are five columns which outline the year, state, type of energy producer, energy source, and the total generation from each source. This data set contains over 50,000 rows of data ranging from 1990 to 2018. This source was accessed from the U.S. Energy Information Administration. A strength of this dataset is that it breaks down the amount of energy produced in a year by a state also by the type of producer and source. 

[Net Generation by State by Type of Producer by Energy Source (EIA-906, EIA-920, and EIA-923)1](https://www.eia.gov/electricity/data/state/)

### 4.0 Information Visualization
For the Carbon Dioxide Emissions plot on the first page, we utilized a stacked area chart. This is valuable because it shows how each non-renewable energy source contributes to the overall carbon dioxide emissions of energy production. This visualization is valuable to the question because it shows why the question is relevant today. The gist is energy is a major contributor to greenhouse gases in the form of carbon dioxide and thus must be addressed, namely by switching to renewables.

For the current energy production by state, it was best to use an interactive map of the United States in order to display the current total energy output. We thought this was ideal because it provided a simple visual aid, while simultaneously providing pertinent numeric information. This visualization provides context to the user regarding the magnitude of the actual energy production per state, displaying that many states are experimenting with different methods of renewable energy creation for maximum output. If the user wishes, he/she could also explore to see what states are lacking in renewable energy production and compare it to others.
 
For the potential energy production, it was best to include a bar chart. We utilized this chart to compare the different sources of energy based on their potential output. A bar chart is a good tool to use for comparison, and the state selection menu made it easy to see which states have room for improvement in the various kinds of renewable energy production. 




What is required:
You describe your approach for visualizing the data sets. This section should be quite closely linked to your research questions. You describe the specific choices you’ve made for visualizing the data

### 5.0 Technical Description of Shiny Application
You describe how your Shiny application is built. You describe its major components and how they work. Key questions to answer: (1) We loaded our data in comma separated values files. (2) Some major libraries that we utilized were tidyr, plotly, ggplot2, htmltools, leaflet, dplyr, and data.table. (3) How did you organize your code (directories and code files)? (4) No questions were answered utilizing statistical analysis or machine learning. 

The major components of our shiny application are the Introduction, Current Energy Data display, Potential Energy Data display, comparisons of renewable energy output amongst states, technical description, and conclusion. The introduction functions to introduce the user to the problem situation at hand. It contains a fair amount of verbal information as well as a data visualization to reveal the effects of non-renewable energy on carbon dioxide emissions, and hence climate change. 

The current energy data tab contains an interactive map created through leaflet that shows the total current renewable energy production by state as you zoom in. The potential energy data has a drop down to allow you to select the state and then displays a bar graph comparing geothermal, onshore wind, and hydropower. 

The comparison portion requires a user to select a particular dataset (the potential energy dataset or the current energy dataset) and then constructs a bar graph based on the total energy output of geothermal, onshore wind, and hydropower energy in the selected dataset. 

The tech is a rationalization of why we selected the visualization methods that we did as well as the actual content of the our report. Lastly, the conclusion houses our analysis of the project as well as a description of the team and its members. In order to complete all of this, we loaded our data in comma separated values files, and utilized the following packages: tidyr, ggplot2, plotly, htmltools, leaflet, and dplyr. Unfortunately, we did not have a well-thought-out organizational system for our directories and files, so they’re all simply in our github. We also did not answer any questions using machine learning because we did not have the sheer amount of data required to do so. As far as statistical analysis goes, we aggregated and summed up a lot of data to form total counts for energy production.

### 6.0 Conclusion
With large scale projects, there comes difficulty organizing everyone’s information (especially in our GitHub repo). Thus, our group struggled slightly with organizing our code and making sure everything worked well together. However, we still managed to work through this challenge as a team. Subsequently, our collaborative skills recall shown through as we crossed the finish line together. 
 
Overall, we learned that even with our minimal knowledge we can make an impact on real world problems via critically thinking and teamwork. Environmental issues are one the forefront of our world concerns, thus it is important to approach these issues and be able to think of a solution to a problem. There is so much room for improvement when it comes to our energy production and our analysis showed that. Though it is contrastive to recognize our progress, there is always room for improvement. For an example, we could have provided more statistical analysis by calculating the max and mean energy production for each state. Lawmakers should realize where those improvements are best implemented. 
 
As a group, we learned that we are capable of teamwork and critical thinking. We are confident moving forward with other personal or academic related projects. As we come to the end of this project, allow us to introduce ourselves:

Jenna: Environmental studies, Spokane, Corgis 

Vicky: Informatics, China, golden retrievers 

Madeline: Linguistics, Kalamazoo, cats

Daniel: Design, Mercer Island, seahorses 


### Acknowledgements 
We would like to acknowledge Andrey, our TA, for helping us along the way.

### References
[United-states-renewable-energy-technical-potential-1.csv](https://data.world/us-doe-gov/6a295b3b-31ff-440f-acef-f4f91760ff27/workspace/file?filename=united-states-renewable-energy-technical-potential-1.csv)
 
[Net Generation by State by Type of Producer by Energy Source (EIA-906, EIA-920, and EIA-923)1](https://www.eia.gov/electricity/data/state/)

### Appendix 1: Data Dictionary
Variable Name | Description | Data Type | Measurement Type
------------- | ----------- | --------- | ----------------
Year | The time at which the data point was collected | Ordinal | Calendar Year
State | The location in which the data point was collected | Nominal | State name
Energy Source | The source the energy is generated from | Nominal | Source Name
Generation | Energy produced | Ratio | Megawatthours
Urban Utility scale | Solar generation that feeds into the grid based on urban requirements | Ratio | GWH, GW, KM2
Rural Utility Scale | Solar generation that feeds into the grid based on rural requirements | Ratio | GWH, GW, KM2
Rooftop | Solar energy generated from rooftops | Ratio | GWH, GW
CSP | Concentrated solar power that utilizes lenses or mirrors to concentrate a large area of sunlight into a smaller one | Ratio | GWH, GW, KM2
Onshore Wind | Energy produced by windmills on land | Ratio | GWH, GW
Offshore Wind | Energy produced by windmills in water | Ratio | GWH, GW
Biopower Solid | Energy produced by solid biofuels like wood, leaves, dung | Ratio | GWH, GW
Biopower Gas | Energy produced by gaseous biofuels like ethanol, biodiesel | Ratio | GWH, GW
Geothermal | Energy produced by the internal heat of the earth | Ratio | GWH, GW
Hydropower | Energy produced by moving water, typically dams | Ratio | GWH, GW
Carbon Dioxide Emissions | How much carbon dioxide resulted from the use of the energy source | Ratio | Million Metric Tons


### Appendix 2: Reflections
In this appendix each team member should write a personal reflection on the project [> 150 words]. Topics might include: What you learned, what you found satisfying/frustrating, what you would do differently in the future, how the project positioned you develop your identity for coder, thinker, and innovator, and so forth.

**Daniel:**

While working on this project, our group has stumbled upon a myriad of obstacles. Personally, I learned how to collaborate in a team environment but also how to delegate and maintain responsibility for my own tasks. Each member was responsible for one data visualization and during the creation of my own, I attempted to go out of my comfort zone and create a fully functional interactive map. It was definitely frustrating merging our code and attempting to debug certain functions in our server file. I think the project helped orient myself as an innovator because I was constantly thinking of new ways to excite the team and bring new ideas to the table to help develop more creative solutions.

**Madeline:**

This project has provided a multitude of personal and collaborative challenges. While learning a new programming technique, it was a well-received challenge to also work with my teammates to produce a well designed product. This project definitely pushed me to think in a critical sense about real issues facing our world today and how to accurately display the analysis of those issue. In the future, I hope to continue to think creatively and work collaboratively to wrangle environmental issues and beyond.

**Jenna:**

Over the course of the project I learned how to better collaborate with others while coding. The majority of this class I worked alone on the homework, however, working on this project helped me realize how beneficial it is to work with others, especially when debugging. In the future I think I would choose a more specific, potentially more historic case with clearer data. This is because at first it was fairly hard to find datasets, then we kind of settled on the datasets that we found which were a little challenging to work with. I feel as if the project prepared me greatly in the ways of coder and thinker by having me think to create the question and format of our report and code to create accessible visualizations. I think we also did not do a great job of organizing our directories and files within github and utilizing github to its full potential so many things became fairly messy as we progressed through the project. 
 
### Appendix 3: Use of Envisioning Cards
We approached our project with the following Envisioning Cards in mind: 

Envisioning Card | Relationship to Project
---------------- | -----------------------
Political Realities | In terms of political realities, there could be issues in regulating renewable energy because of inconsistencies in federal, state, and local laws. This is something we regularly encounter in the United States, for example how recreational marijuana is legal in the state of Washington, but illegal federally. 
Environmental Sustainability | Our project is about environmental sustainability because relying on fossil fuels is not sustainable. In terms of environmental sustainability, switching to renewables is one of the most impactful ways to slow climate change. 
Long-Term Health and Well-Being | Our project relates to long-term health and well-being because of all of the negative health and quality of life issues associated with climate change. 
Diverse Geographies | We acknowledge that our dataset incorporates information on diverse geographies by separating data by state (therefore separating their geographies on that level), however it could be separated by a smaller scale like county and provide even more accountability for diverse geographies within states. For instance, Washington state has one of the most diverse topographies in America, which could greatly impact energy production source.