**LULEÅ UNIVERSITY OF TECHNOLOGY**

**Data Visualization (D7055E)**

**Assignment 2**

**Teacher:** Dr. Madhu Kumari

**Students:** Dustin Joosen, Qasib Rashid, Samuel Babinski, Yulia Muzhchinina

**Autumn 2026**
# 1.  Obesity Spread Across US States
The purpose of this question is to understand and visualize the spread of obesity across the US. This visualization could be presented to health authorities so that appropriate planning can be carried out for the future, as obesity is associated with other health issues. It is important to understand where resources should be allocated and which areas need more attention.

To do so, we collected the provided US obesity data and, after some data preparation, merged it with the US geographical boundaries. We used a choropleth map with the Albers Equal Area projection. The visualization was created layer by layer using a base map, a choropleth layer, additional polygon layers for highlighting and annotations to show the exact values.

Different shades of red were used to visualize the intensity of obesity rates. The states with the highest and lowest obesity rates were highlighted in blue and green, respectively. Alaska, Hawaii and Puerto Rico were excluded to focus on the contiguous US.

From the visualization, we can see that Louisiana has the highest obesity rate of 36.2%, while Colorado has the lowest rate of 20.2%. Higher obesity rates may lead to increased healthcare costs and economic losses. Furthermore, we can observe that the southern part of the US generally has higher obesity rates.

**Figure 1: Obesity rates (%) across the contiguous US; highest in Louisiana (36.2%), lowest in Colorado (20.2%).**
# 2. Voronoi Diagram of US City Elevations
In question 2, we are asked to provide a visualization to help the viewer understand how elevation is distributed across the contiguous US. Since the provided elevation data is based on individual city locations, we need to use a smoothing technique and spread the values across geographical areas.

This visualization could be useful for different sectors, such as the construction sector, where elevation information can be useful for planning roads and avoiding unnecessary excavation.

To do so, we used the provided city data containing elevation values and the geographical boundaries from the shapefile. We further used Gaussian kernel smoothing to calculate weighted averages, where nearby cities have more influence on the elevation values than cities further away.

We used a Voronoi diagram to create areas around the city locations. Since these areas can extend outside the US boundaries, we also used clipping. Albers Equal Area was again used as the projection, and the terrain color scheme was used to represent different elevation levels.

From the visualization, we can see that large areas in the western part of the US have elevations above 4,000 feet, while the eastern and coastal areas generally have lower elevations. We can also observe that the polygons are smaller in the eastern part, which indicates that the cities in our dataset are closer to each other.

The visualization shows smoothed elevation values and not the exact elevation at every location.

**Figure 2: Voronoi diagram of smoothed elevations (feet) across the contiguous US.**
# 3. Distribution of School Levels
The purpose of question 3 is to understand how elementary and high schools are distributed across the US. The results could be presented to educational authorities for better school planning and resource allocation.

To do so, we used the provided school data and the US geographical boundaries. Since the dataset contained different school levels, we filtered only elementary and high schools. We further grouped the data by state and school level to get the total number of schools in each state. The data was then merged with the geographical boundaries. Again, Alaska, Hawaii and Puerto Rico were excluded.

For the visualization, we used choropleth maps with the Albers Equal Area projection. For the design, we used two subplots in one row to make it easier for the viewer to compare the results. Different shades of blue were used to show the number of schools. Red and pink borders were used to highlight the highest and lowest values.

From the results, we can see that California has the highest number of elementary schools (5,124), while Vermont has the lowest number (77). Texas has the highest number of high schools (2,193), while Vermont has the lowest number (44).

We also need to consider that we have only visualized the total number of schools without considering the population of each state.

**Figure 3: Number of elementary and high schools per state across the contiguous US.**

# 
# 4. Distribution of Full-Time Teachers
The purpose of question 4 is to understand how elementary and high school teachers are distributed across the US and identify the states with the highest and lowest number of teachers. This visualization could be useful for teacher allocation and planning of teacher recruitment.

To achieve this, we used the same prepared data as in question 3 and focused on FT_TEACHER. We further cleaned the data by removing negative values, where we assumed that -999 represents missing or unavailable data.

We further grouped the data by state and school level and used sum to get the total number of teachers for both elementary and high schools. We then merged the data with the US geographical boundaries. Again, Alaska, Hawaii and Puerto Rico were excluded.

For the visualization, we used the same approach as in question 3, where the maps were created layer by layer using choropleth maps, Albers Equal Area projection and two subplots.

From the visualization, we can see that Texas has the highest reported number of elementary school teachers (191,291), while Utah has the lowest number (696). Furthermore, Texas also has the highest reported number of high school teachers (91,137), while the lowest number is again in Utah (116).

We also need to consider the missing values when analyzing the results, especially for Utah, where 785 school records contained missing teacher information.

**Figure 4: Number of elementary and high school teachers per state across the contiguous US.**
# 5. Enrollment Distribution and Comparison
In this question, we want to understand how students are distributed across the US and compare the results with the number of schools and full-time teachers, which we studied in questions 3 and 4.

To achieve this, we used the provided school data and focused on ENROLLMENT. We removed the negative values and further grouped the data by state and school level. We used sum to get the total number of students and then merged the data with the US geographical boundaries. We used the same visualization approach as in the previous questions.

From the results, we can see that California has the highest number of elementary schools and also the highest number of elementary school students. Furthermore, Texas has the highest number of high schools and the highest reported number of high school teachers, while California has the highest number of high school students.

We can also see that Vermont has the lowest number of schools and students in both school levels, while Utah has the lowest reported number of teachers. However, we need to consider the missing teacher information in Utah when comparing the results.

To calculate the student-teacher ratio, we included all school levels and removed records with negative enrollment or teacher values. We grouped the data by state and divided the total number of students by the total number of full-time teachers.

**Figure** **5: Number of high school students per state across the contiguous US.**

**Figure** **6: Number of elementary school students per state across the contiguous US.**

From the visualization, we can see that New Hampshire (11.32), Maine (11.41) and Vermont (11.41) have the lowest student-teacher ratios. These three states were highlighted in red to make it easier for the viewer to identify them.

# 
**Figure 7: Student-teacher ratio per state; the three lowest ratios highlighted in red.**

6. Visualization Story Using Geodataset

**Two Chicagos: Where Poverty, Health and Safety Overlap**

**Figure 8: Health and inequality across Chicago's 77 community areas**

Chicago's 77 community areas differ sharply in income, health and safety. Using the GeoDa Chicago health dataset, these maps ask whether the same neighborhoods carry several burdens at once.

**Poverty.** Rates range from 2% in Edison Park to nearly 50% in Englewood, West Garfield Park and Washington Park. High poverty is concentrated on the West and South Sides, while the North Side and lakefront are mostly below 13%.

**Low birth weight.** Rates range from 3 to 19 per 100 births, highest in Avalon Park, Washington Heights, Fuller Park, Washington Park and Woodlawn. The darkest areas fall in the same South and West Side belt as poverty.

**Violent crime.** Rates are roughly 15 times higher in Fuller Park, Englewood and Washington Park (about 0.09–0.10) than in Forest Glen, Edison Park and North Center (about 0.004–0.007).

**Conclusion.** The three patterns overlap closely: poverty correlates with violent crime (r = 0.82) and low birth weight (r = 0.65), and the latter two correlate with each other (r = 0.80). Washington Park ranks near the top on all three. Disadvantage stacks up in the same places, so combining health and safety interventions in these areas may be more effective than treating each separately.

*Caveat: correlation isn't causation, and the figures are area averages from a single snapshot. Areas with small residential populations (e.g., O'Hare, Riverdale) have unstable rates.*

*Source:* *GeoDa* *Center, via* `geodatasets` *(geoda.chicago_health).*
