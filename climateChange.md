# I. Introduction & Objectives
Global warming and climate change are having a significant impact on the world's weather patterns. It is caused by the release of greenhouse gasses into the atmosphere, which trap heat and cause the planet to warm. Some of the common effects of climate change include:
* Rising sea levels: As the planet warms, the ice caps and glaciers are melting, which is causing sea levels to rise. This is a threat to coastal communities around the world.
* More extreme weather events: Climate change is causing more extreme weather events, such as hurricanes, floods, and droughts. These events can cause widespread damage and loss of life.
* Changes in plant and animal life: Climate change is causing changes in plant and animal life. Some species are moving to new areas in search of cooler temperatures, while others are becoming extinct.
* Changes in agriculture: Climate change is making it more difficult to grow crops in some areas. This is a threat to food security.
   The effects of climate change on weather patterns are complex and vary from region to region. However, some general trends can be observed. In general, temperatures are rising worldwide, and this is leading to changes in precipitation patterns. In some areas, this is leading to more droughts, while in others it is leading to more flooding. It is also causing changes in the frequency and intensity of extreme weather events, such as heat waves, storms, and floods. These events can have a devastating impact on people and the environment [1].
   The impact of climate change on snow in the U.S. is already being felt. The amount of snow that falls has decreased significantly since the 1970s [2]. This could lead to shorter ski seasons and less snow for winter recreation. Climate change is also causing changes in the timing of snowfall, which is making it more difficult to plan for winter activities. The correlation between temperature and revenue from the ski industry may have reasonable trends. As temperatures rise, ski resorts may have fewer visitors and lower revenue. This is because skiers are less likely to visit resorts when the snow is not reliable.
   The news media has also been reporting on the effects of climate change on the ski industry [3]. In recent years, there have been numerous articles and reports about how climate change is making it harder for ski resorts to operate.
   Therefore, understanding how global warming will impact tourism in various locations can help us plan and adapt tourism strategies in a timely and sustainable manner.
   The purpose of this study is to assess the impact of climate change on the U.S. land temperature and average snow pattern. The study will examine the following:
1. The impact of the U.S. land temperature on snow coverage area.
2. The analytics of time series data on how the U.S. tourism industry needs to adapt the strategies.

# II. Dataset
   The study uses the “NOAA U.S. Climate Gridded Dataset (NClimGrid)” to make an analysis of the changing of temperature in all states over the U.S. together with “Monthly Area of Snow Extent” to make a descriptive analysis of snow coverage area in North America Region.
## EpiNOAA - NOAA U.S. Climate Gridded Dataset (NClimGrid)
   The first dataset, NOAA U.S. Climate Gridded Dataset (NClimGrid) [4], consists of four climate variables derived from the GHCN-D dataset: maximum temperature, minimum temperature, average temperature and precipitation. Each file provides monthly values in a 5x5 lat/lon grid for the Continental United States. Data is available from 1895 to the present. For this study we use a derived version of the dataset called “EpiNOAA”. EpiNOAA is an analysis ready dataset that consists of a daily time-series of nClimGrid measures (maximum temperature, minimum temperature, average temperature, and precipitation) at the county scale. Each file provides daily values for the Continental United States. Data is available from 1951 to the present. Daily data are updated every 3 days with a preliminary data file. In this dataset, there are data fields as in Table 1.
## Monthly Area of Snow Extent
   The second dataset, Monthly Area of Snow Extent [5], is from the Rutgers Global Snow Lab. It shows the monthly area of snow cover in the Northern Hemisphere. The data is available from 1967 to the present. The data is presented in a table which the fields are as in Table 2.

Both datasets are fed to the system by using our constructed data pipeline ingestion, storage, analysis, and visualization to find the answer for the study.

# III. 5Vs of Data
## Volume
   The volume of data refers to the amount of data that is collected and stored. Big data can be terabytes, petabytes, or even exabytes in size. In the case of the NOAA U.S. Climate Gridded Dataset (NClimGrid), contains a significant volume of data as it covers the entire county in every state in the U.S. and includes temporal data since 1951 to present.
## Velocity
   The velocity of data refers to the speed at which data is generated and processed. Big data can be generated in real time, or it can be collected over a period of time. For NClimGrid, the data may exhibit varying rates of change over time, such as temperature fluctuations or rainfall patterns within short intervals.
##Variety
  The variety of data refers to the different types of data that are collected. Big data can include structured data, unstructured data, and semi-structured data. The datasets in this study come from two sources: the U.S. National Oceanic and Atmospheric Administration (NOAA) and the Rutgers University Snow Lab. The NOAA dataset includes county-level temperature and precipitation data, while the Rutgers dataset includes area of snow coverage data. Both datasets contain numerical and categorical data. Therefore, we must consider all layers of data analysis when working with these datasets.
##Veracity
  The veracity of data refers to the accuracy and reliability of the data. Big data can be noisy and contain errors. NClimGrid has undergone certification and validation by NOAA, a reputable government agency specializing in climatology. However, ensuring data veracity is essential through verification and assessment for reliable analysis.
##Value
  The value of data refers to the insights that can be gained from the data. Big data can  be used to make better decisions, improve products and services, and identify new opportunities. NClimGrid holds significant value, enabling environmental planning, agricultural decision-making, public dissemination of weather information, and facilitating climate-related research within the United States. The value derived from such analyses can enhance planning and decision-making processes by providing more confidence in utilizing weather data. Where an area of snow coverage dataset can be used to identify a correlation of snow area and the terrestrial temperature.






***
