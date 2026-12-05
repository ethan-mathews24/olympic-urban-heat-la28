# Examining the Urban Heat Island Effect Around Los Angeles 2028 Olympic Facilities.


<p align ="center">
<img src="images/olympics.png" width="75%">
</p>

<p align ="center">
<a href ="https://www.self.com/story/what-we-know-2028-olympics-los-angeles">LA Games</a>
</p>



## Purpose of this Repository 

Los Angeles will host the 2028 Summer Olympic and Paralympic Games (LA28) in July and August, during peak summer heat. Many events will take place in existing stadiums, arenas and parks spread across the Los Angeles area, and heat is a major concern for athletes, workers and spectators. LA28 has pledged to include shade planning and heat mitigation in its preparations for the Games, and regional efforts such as ShadeLA aim to add shade around Olympic venues and in the city’s most heat-vulnerable neighborhoods (UCLA Newsroom, 2025).

In this task, you will do an analysis using Landsat surface temperature data: on a clear summer day, which LA28 facilities sit in areas hotter or cooler than the Los Angeles urban area as a whole, and by how much? You will answer this question in relative terms: how many degrees above or below the urban area’s average each facility is, on the same date.



## File Structure 

```
olympic-urban-heat-la28
|
├── data
│   ├── la28-facilities.csv
│   └── tl_2026_us_uac20
├── images
|   ├── final.png
│   └── olympics.png
├── LICENSE
├── README.md
└── urban-heat.ipynb
```



## Repository Contents

The `data` folder contains the data used for this analysis.

The `images` folder contains images that were used for the README and results section.



## Results 

![](images/final.png)



## Data Information/Access

This analysis includes three datasets:

1. **Landsat Collection 2 Level-2 surface temperature**: Access the `landsat-c2-l2` collection from the [Microsoft Planetary Computer STAC catalog](https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2). The analysis uses the surface temperature asset (`lwir11`). Pixels are 30 m, resampled from the thermal sensor’s native 100 m resolution.

2. **Los Angeles urban area**: The [urban area polygons from the Census Bureau’s 2026 TIGER/Line shapefiles](https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.2026.html#form-dropdown-790442341). The Census defines urban areas as densely developed territory, so the average temperature over this polygon represents the city people live in, without the mountains, desert or ocean that a county or city boundary would include. This is the reference the analysis uses to compare each facility to. The name for the LA area is Los Angeles–Long Beach–Anaheim, CA.

3. **LA28 facilities**: A `.csv` file with the 19 permanent LA28 competition facilities in the Los Angeles area, with their approximate coordinates. The list comes from the official [LA28 venue list](https://la28.org/en/games-plan/venues.html), cross-referenced with the venue statuses on [Wikipedia](https://en.wikipedia.org/wiki/Venues_of_the_2028_Summer_Olympics_and_Paralympics). It includes stadiums and arenas and other permanent sites. It leaves out:

    - temporary venues (e.g. Venice Beach, Sepulveda Basin), since Landsat can only see what is built today;
    - water venues (e.g. the Port of Los Angeles, Long Beach Marine Stadium), since over water Landsat measures the water surface;
    - venues outside the Los Angeles area (e.g. Trestles, Oklahoma City, and the football stadiums in other cities).

All 19 facilities are inside the Los Angeles urban area. The CSV file `la28-facilities.csv` is in the course data directory but you must be a student of the course to access it. A copy can be found [here](https://drive.google.com/file/d/1XnC_8b18degmqpTXWZU0W1ESLpOcUL-6/view?usp=sharing)



## Authors and Contributors

Author: [Ethan Mathews](https://github.com/ethan-mathews24)

Contributor: [Carmen Galaz García](https://github.com/carmengg)


## References 

UCLA Luskin Center for Innovation. (July 16, 2025) UCLA teams up with USC and civic partners to cool the los angeles region. **UCLA Newsroom.** https://newsroom.ucla.edu/releases/ucla-usc-civic-partners-shade-los-angeles

U.S. Geological Survey. (2026). Landsat Collection 2 Level-2. **Microsoft Planetary Computer.** https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2. [Accessed: Nov. 24, 2026]

U.S. Census Bureau. (2026, October 14). TIGER/Line Shapefiles. **Census.Gov.** https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.2026.html. [Accessed: Nov. 24, 2026]

LA28. (2026). Venues. **LA28.** https://la28.org/en/games-plan/venues.html. [Accessed: Nov. 24, 2026]

Wikipedia contributors. (2024, October 31). Venues of the 2028 Summer Olympics and Paralympics. 
**Wikipedia.** https://en.wikipedia.org/wiki/Venues_of_the_2028_Summer_Olympics_and_Paralympics. [Accessed: Nov. 24, 2026]

