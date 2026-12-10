# Bull Kelp (Nereocystis luetkeana) Monitoring Data Visualization Dashboard

>  Here we will explore the best ways to present Northwest Strait Commission (NWSC) - Marine Resource Committee (MRC) kelp forest monitoring dataset which includes a variety of health metrics taken from June - September in the years 2015 - 2025. As a proof of concept we will focus on the Possession Point monitoring site and expand to other sites in the future. 

---

## Project Overview

- **Objective:** Scientific datasets can often present challenges when it comes to communicating their meaning, here we seek to find the best ways to present complicated and incomplete environmental datasets.
- **Domain:** Ecology

---

## Project Structure

```
├── data/                 # Raw and processed data
├── code/                 # Jupyter notebooks and Python scripts
└── README.md             # Project documentation
```

---

## Data

Individual cleaned data sets can be located in the "cleaned_eda" code notebook under "Kelp_DataVis.ipynb". 

- **Source:**
- NWS-MRC Kayak Kelp Monitoring Data - "SoundIQ Data Cleaning"
 	- Community Science Monitoring Efforts Performed by the Marine Resource Committees (MRCs), 	funded and managed by Northwest 		Straits Commission (NWSC) 2015 - 2024.
	- We have been given special permission to use a larger data set, however, the public version is available at: 						https://experience.arcgis.com/experience/5416ae7c51ae4244a1a42ba679c1479f/page/ 
  
- **Description:**
	- A census dataset created with the express aim to monitor the location, spatial migration, and area of kelp forests around the Puget Sound. In addition this data set contains Sea Surface Temperature Data and Kelp Expression Area in Acres at 31 sites across the Salish Sea. We expect to see relationships between location and Kelp Expression Area, where different locations may have smaller or greater kelp expansions depending on their conditions. One goal with this data set would be to visualize the change in area of kelp over time.

-  **License:**
	Data used in our specific project is not for public use or publication. 
  

- **Source:**
- Island County MRC Conductivity, Temperature & Dissolved Solids Monitoring - "CTD Cleaning"
	- Salinity & Temperature data taken at select kelp sites in 2015 - 2017 & all sites in 2025
	- Not publicly available.
  
- **Description:**
	- A shorter dataset taken during surveys from sea surface to benthos of temperature and salinity (via converted conductivity) at 4 data points around the perimeter of the kelp perimeter. A relationship we expect to find is an increase of salinity with temperature. An increase in temperature can lead to water evaporation, hence increasing salinity as the solution becomes less diluted. After merging with other data sets, our goal would be determining if salinity or temperature has an impact on kelp growth.
  
- **License:**
	Data used in our specific project is not for public use or publication.

- **Source:** 
- NWS-MRC Kayak Kelp Monitoring Latitude-Longitude Data - "Locations Cleaning"
	- Not publicly available.
  
- **Description:**
	- A small dataset containing latitude and longitude coordinates for multiple kelp bed sites.  We plan to use these coordinates to build site maps, helping us to visualize different spatial relationships between variables. The lat-lon coordinates will be especially helpful as we aim to visualize the change in kelp area across location. 
  
- **License:**
	Data used in our specific project is not for public use or publication. 
---

## Analysis

The notebooks should be run in this order:

1.	1. [Kelp Data Visualization (Cleaning & EDA)](https://elliswebb.github.io/Kelp_DataVis_Dashboard/code/final_eda/Kelp_DataVis.html)

---

## Results



## Authors
- Carter Ellis- [@EllisWebb](github.com/EllisWebb)

- Ahrial Young - [@ayoung42](https://github.com/ayoung42)
  
- Sydney Golden- [@sgolden3](github.com/sgolden3)

- Jamil Ditter - [@jamilditter](github.com/jamilditter)

- Travis St Peter [@TravisStPeterSU](github.com/TravisStPeterSU)

---

## License

Licenses outside of data copyright and the MIT License are not applicable. 
- see the [LICENSE](LICENSE) file for details.

---

## Acknowledgements
Thanks to NWSC Employees Jeff Whitty, Leah Skare, and Suzanne Shull for collating and QA/QCing the data, not to mention the day to day work they do to manage the Kelp Monitoring Data. 

Thanks to all MRC volunteers for hundreds of hours on the water collecting data. 


