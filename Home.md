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
<b id="docs-internal-guid-a86bb184-7fff-d232-4e49-e5586fd99893" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; font-weight: normal;"><p dir="ltr" style="line-height: 1.38; text-align: center; margin-top: 0pt; margin-bottom: 10pt;"><span style="font-size: 9pt; font-family: Georgia; color: rgb(0, 0, 0); background-color: transparent; font-weight: 700; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-variant-alternates: normal; font-variant-numeric: normal; font-variant-east-asian: normal; font-variant-position: normal; text-decoration: none; vertical-align: baseline; white-space: pre-wrap;">Table 1. </span><span style="font-size: 9pt; font-family: Georgia; color: rgb(0, 0, 0); background-color: transparent; font-weight: 400; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-variant-alternates: normal; font-variant-numeric: normal; font-variant-east-asian: normal; font-variant-position: normal; text-decoration: none; vertical-align: baseline; white-space: pre-wrap;">Data fields of EpiNOAA - NOAA U.S. Climate Gridded Dataset </span></p><div dir="ltr" align="center" style="margin-left: 0pt;">

Field | Description and format
-- | --
date | The date of the weather observation (format : mm/dd/yyyy)
year | The year of the weather observation (format : yyyy)
month | The month of the weather observation (format : mm)
day | The day of the month of the weather (format : dd)
state | The state in which the weather observation was taken (format : XX two abbreviations characters)
county | The sub-area of the state in which the weather observation was taken
region_code | The code which indicate state-county
prcp | The amount of precipitation that fell on the day of the weather observation in millimeters (mm)
tavg | The average temperature for the day of the weather observation in degree celsius (OC)
tmin | The minimum temperature for the day of the weather observation in degree celsius (OC)
tmax | The maximum temperature for the day of the weather observation in degree celsius (OC)

</div></b>
## Monthly Area of Snow Extent
   The second dataset, Monthly Area of Snow Extent [5], is from the Rutgers Global Snow Lab. It shows the monthly area of snow cover in the Northern Hemisphere. The data is available from 1967 to the present. The data is presented in a table which the fields are as in Table 2.
<b id="docs-internal-guid-bec9c9cb-7fff-a3a0-4ed2-85ad2ab5c7ca" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; font-weight: normal;"><p dir="ltr" style="line-height: 1.38; text-align: center; margin-top: 0pt; margin-bottom: 10pt;"><span style="font-size: 9pt; font-family: Georgia; color: rgb(0, 0, 0); background-color: transparent; font-weight: 700; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-variant-alternates: normal; font-variant-numeric: normal; font-variant-east-asian: normal; font-variant-position: normal; text-decoration: none; vertical-align: baseline; white-space: pre-wrap;">Table 2. </span><span style="font-size: 9pt; font-family: Georgia; color: rgb(0, 0, 0); background-color: transparent; font-weight: 400; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-variant-alternates: normal; font-variant-numeric: normal; font-variant-east-asian: normal; font-variant-position: normal; text-decoration: none; vertical-align: baseline; white-space: pre-wrap;">Data fields of Monthly Area of Snow Extent dataset</span></p><div dir="ltr" align="center" style="margin-left: 0pt;">

Field | Description and format
-- | --
Year | The year of the snow cover observation
Month | The month of the snow cover observation
N.Hemisphere | The area of snow cover in the Northern Hemisphere in million square kilometers
Eurasia | The area of snow cover in Eurasia in million square kilometers
N.America | The area of snow cover in North America in million square kilometers
N.America (no Greenland) | The area of snow cover in North America excluding Greenland in million square kilometers

</div></b>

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
  The value of data refers to the insights that can be gained from the data. Big data can be used to make better decisions, improve products and services, and identify new opportunities. NClimGrid holds significant value, enabling environmental planning, agricultural decision-making, public dissemination of weather information, and facilitating climate-related research within the United States. The value derived from such analyses can enhance planning and decision-making processes by providing more confidence in utilizing weather data. Where an area of snow coverage dataset can be used to identify a correlation of snow area and the terrestrial temperature.

# IV. Architecture of Data Pipeline
Our study proposes a data pipeline architecture that is guided by the six pillars of the AWS well-architected framework. Figure 1 shows the proposed data pipeline.

![](https://github.com/golf-ratch/climateChangeCS653/blob/8186c0c466847705e3c6443185dea970a9462e6f/data%20pipeline%20architecture.png)
Figure 1. The proposed data pipeline. Beginning with the AWS Cloud9 for running scripts to get datasets from the outside of an AWS account then load into buckets. Then create crawlers to get the schemas of datasets and create databases and tables. After that, Amazon Athena can analyze data by querying data from the datasets and create views that will be stored in the view bucket. Finally, Amazon QuickSight can use the results in the view bucket to visualize the information.

The data pipeline is designed by considering the six pillars of the AWS Well-Architected Framework, as follows:
## Operational excellence
The designed data pipeline can effectively achieve the analysis objectives. It minimizes operation costs through good cost optimization. It also requires less time for analysis as the results are stored in a bucket for visualization.
## Reliability
AWS Glue is used to automatically discover the schema and metadata of data. In addition to that, a Data Engineer can also make further adjustments or modifications to the schema. This provides flexibility in handling data transformations and allows for adaptable changes to the incoming data.
## Performance efficiency
Choosing to use Parquet file format, which is a column-based storage, allows for faster data access when retrieving data by columns. Additionally, Parquet files have a small file size, resulting in space-saving storage.
## Security
During the work process, we follow the “least privilege” principles, an IAM role named “Engineer role” and “Scientist role” is assigned. This role effectively controls access, allowing limited usage of specific services such as S3, Amazon Athena, Amazon Quicksight, and AWS Glue. For the engineer role responsible for building the data pipeline, full access and utilization of all services are granted. However, for the scientist role, they are restricted to only viewing data within all buckets, querying data using Amazon Athena, and creating visualizations in Amazon Quicksight.
## Cost optimization
Some portions of the data, originally in CSV files, are converted to Parquet format to reduce the storage size in S3. Athena is utilized to create views, which are then stored in S3 for visualization purposes in Amazon QuickSight. Storing the data as views helps reduce the amount of data being imported into Amazon QuickSight.
Sustainability
The project currently utilizes data only from the USA. However, in the future, if it becomes possible to incorporate temperature data from all countries around the world, the analysis coverage will significantly increase. This would enable analyzing the temperature of the entire globe consistently.




***

