Zero emission trucks production monitoring analysis
Python Data Analytics — Final Project
OBJECTIVE OF THE PROJECT
• To analyse and explore electric vehicle (EV) specifications including battery capacity,
range, speed, acceleration, and price.
• To identify relationships between key EV performance metrics such as battery size,
range, and price.
• To compare EV specifications across different brands and vehicle groups (Sprinters &
Vans vs. Trucks).
• To examine how efficiency and battery capacity correlate with pricing in the EV market.
• To visualize trends and patterns in EV data using a variety of data analytics techniques.
• To generate actionable insights that can aid consumers and industry stakeholders in
understanding the EV market.
DATASET DESCRIPTION
SOURCE : Electric Vehicle Database / Mendeley
FILE FORMAT : CSV
Location : Electric Commercial Vehicles Specifications
Year/Timeline : Data collected during the period 2017 to 2025
ATTRIBUTE DETAILS
Column Name Data Type Description
Brand Object Manufacturer / Brand of the
EV
Model Object Specific model name
Group Object Vehicle category: Sprinters &
Vans or Trucks
Issue Object Availability date or issue year
Column Name Data Type Description
kWh useable battery Float Useable battery capacity in
kilowatt-hours
acceleration Float 0-100 km/h acceleration in
seconds
top speed Integer Maximum speed in km/h
Range Integer Maximum range in km on a
full charge
Efficiency Float Energy consumption per
distance (Wh/km)
Fastcharge Object Fast charging capability
details
price in EUR Float Vehicle price in Euros
Issue_Year Integer Year the model was released
or available
TOOLS & LIBRARIES USED
• Google Colab
• Pandas as pd
• Seaborn as sns
• Matplotlib as plt
• Numpy as np
• Sklearn
• Re
• Plotly.express as px
• Scipy / stats
INITIAL EDA BEFORE PREPROCESSING
• Displayed the first few rows using head()
• Displayed essential dataset information using info()
• Listed all columns using .columns attribute
• Calculated dataset dimensions using .shape
• Examined data types of each column using .dtypes
• Examined statistical summary using describe()
DATA CLEANING AND PREPROCESSING
• Checked for duplicate records using duplicated()
• Checked for missing values using isnull()
• Handled missing values with appropriate imputation or removal.
• Used value_counts() to understand distribution of categorical variables.
• Replaced inconsistent brand or category values with standardized ones using replace().
• Extracted Issue_Year from the Issue date column for temporal analysis.
EXPLORATORY DATA ANALYSIS (EDA)
DESCRIPTIVE STATISTICS
• Used describe() to analyze: Mean, Median, Standard Deviation, Min and Max values for
all numerical columns and categorical columns.
UNIVARIATE ANALYSIS
• Distribution of kWh useable battery
• Distribution of acceleration
• Distribution of top speed
• Distribution of Range
• Distribution of Efficiency
• Distribution of price in EUR
• Distribution of Issue_Year
BIVARIATE ANALYSIS
• kWh useable battery vs acceleration
• kWh useable battery vs top speed
• kWh useable battery vs Range
• kWh useable battery vs Efficiency
• kWh useable battery vs price in EUR
• kWh useable battery vs Issue_Year
MULTIVARIATE ANALYSIS
• Correlation heatmap of all numerical variables
• Pair plot of all numerical variables colored by Brand
• Bubble chart: kWh battery vs acceleration (bubble size = top speed)
• Stacked bar chart: average values by brand
DATA VISUALIZATION
Used the following visualizations to understand trends and patterns:
• Histogram — Distribution of each numerical variable
• Violin Plot — Distribution shape and spread per variable
• Scatter Plot — Pairwise relationship analysis between variables
• Bubble Chart — Three-variable relationship (battery, acceleration, top speed)
• Heatmap — Correlation matrix between numerical variables
• Pair Plot — All pairwise relationships colored by brand
• Bar Chart — Frequency and average metrics by brand, model, group
• Pie Chart — Proportion of vehicle groups (Sprinters & Vans vs Trucks)
• Box Plot — Distribution and outlier detection per brand
• Line Plot — Variable trends across dataset indices
INSIGHTS AND CONCLUSIONS
KEY INSIGHTS
• Battery & Price Correlation: A strong positive correlation (0.60) exists between kWh
useable battery and price in EUR, meaning larger batteries significantly drive up EV
prices.
• Battery & Efficiency: A moderate negative correlation (-0.27) between battery size and
efficiency suggests that larger-battery vehicles (typically trucks) are less energy-efficient
per km.
• Range & Battery: A moderate positive correlation (0.27) between range and battery
capacity confirms that more battery generally enables longer range, though efficiency
also plays a role.
• Top Speed Independence: Top speed shows weak correlations with most variables,
suggesting it is more dependent on vehicle engineering than battery size alone.
• Vehicle Groups: The dataset is nearly evenly split — 54.9% Sprinters & Vans vs 45.1%
Trucks — reflecting broad EV market adoption across vehicle classes.
• Brand Diversity: The dataset spans 50+ brands, with Tesla, BYD, and traditional truck
makers (Freightliner, Kenworth) among the most represented.
• Market Trend: Issue_Year data shows growing EV model releases from 2020 onwards,
with peaks in 2021 and 2023–2024, confirming accelerating EV adoption.
• Efficiency Anomaly: Certain models show extremely high efficiency values, likely data
anomalies or different measurement units requiring further investigation.
DESCRIPTIVE ANALYSIS
• Battery capacity is right-skewed — most EVs have batteries under 200 kWh, while a few
heavy-duty trucks exceed 600 kWh.
• Acceleration is concentrated around 12–14 seconds for most commercial vehicles, with
outliers at very fast or very slow ends.
• Top speed is centered around 100–130 km/h, typical for commercial delivery vehicles.
• Range is widely spread from ~150 km to over 1,200 km depending on vehicle class and
battery size.
• Prices are mostly below €100,000, but luxury and heavy-duty models can exceed
€250,000.
DIAGNOSTIC ANALYSIS
• High battery capacity in trucks explains both higher prices and lower efficiency due to
vehicle weight.
• Consumer EVs (vans) tend to have better efficiency ratios than heavy trucks.
• Price variation across brands reflects technology maturity, brand positioning, and vehicle
type.
• The acceleration vs battery bubble chart shows most commercial EVs cluster at moderate
battery sizes with consistent acceleration, while outliers are specialty or premium
vehicles.
PREDICTIVE ANALYSIS
• As battery technology advances, efficiency is expected to improve even for high-capacity
vehicles.
• Prices for EVs with similar battery sizes are likely to decrease over time as production
scales.
• Range is expected to increase as newer models (2024+) adopt higher-density battery
technology.
• Newer issue years are likely associated with better range and efficiency, as reflected in
the positive correlation between Issue_Year and Range (0.27).
PRESCRIPTIVE ANALYSIS
• For fleet operators: Prioritize EVs with high range and moderate battery capacity for best
total cost of ownership.
• For manufacturers: Invest in efficiency improvements to decouple range from raw battery
size.
• For consumers: Use correlation insights to compare price-to-range ratios across brands
before purchasing.
• For policymakers: Support incentives for high-efficiency commercial EVs to accelerate
fleet electrification.
• For data analysts: Focus outlier investigation on Efficiency column for data quality
improvements.
FINAL ANALYTICAL INSIGHT
Battery capacity emerges as the central factor connecting price, range, and efficiency in the EV
market. Larger batteries enable greater range but come at a higher price and reduced efficiency
— particularly for heavy-duty trucks. As the EV market matures, the relationship between
battery size and price is expected to weaken as technology improves, while range and efficiency
continue to rise. Stakeholders can leverage these insights to make informed procurement,
investment, and policy decisions in the growing electric vehicle sector.
CONCLUSION
• The EV dataset was cleaned and analyzed using Python (Pandas, Matplotlib, Seaborn).
• Key relationships between battery capacity, price, range, efficiency, and acceleration were
identified through comprehensive visualizations.
• The dataset covers 50+ brands across two vehicle groups, providing a broad view of the
commercial EV market.
• Correlation analysis confirmed that battery size is the primary driver of both price and
range.
• These insights support better understanding of EV market dynamics and can aid
manufacturers, fleet operators, and policymakers in informed decision-making.
