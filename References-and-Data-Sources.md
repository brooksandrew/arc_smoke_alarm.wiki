#### Related work and references
- The [DataKind DC Data Dive in May](http://www.meetup.com/DataKind-DC/events/220650281/) on Red Cross [Smoke Alarm project](http://www.datakind.org/projects/using-open-data-to-prevent-home-fire-deaths-and-injuries/).

- [Smoke Alarms in U.S. Home Fires](http://www.nfpa.org/research/reports-and-statistics/fire-safety-equipment/smoke-alarms-in-us-home-fires): The most complete research report on Smoke Alarms, from NFPA.

- [enigma.io](http://blog.enigma.io/) did some very impressive work on Smoke Alarms.
	- [New Orleans Outreach Program](http://blog.enigma.io/open-data-and-public-safety/). See more details about the methods and the model in [this report](http://www.nola.gov/performance-and-accountability/nolalytics/files/full-report-on-analytics-informed-smoke-alarm-outr/), highly recommend to read. This is the basis of their more sophisticated work in national level.
	- [National level modeling](http://blog.enigma.io/risk-model-for-residences-without-smoke-alarms/) using the American Community Survey(ACS) and the American Housing Survey(AHS) data. 
		- [Their visualization website](http://labs.enigma.io/smoke-signals/)
		- [github repo](https://github.com/enigma-io/smoke-signals-model), which including a [paper](https://github.com/enigma-io/smoke-signals-model/blob/master/paper/smoke-alarm-risk.pdf) with more details.

- Red Cross [ESRI map](http://arc-nhq-gis.maps.arcgis.com/home/webmap/viewer.html?webmap=0e6044f83c5d4248bb020f364e8f8490)

#### Public Data sources

- [American Community Survey(ACS)](https://www.census.gov/programs-surveys/acs/) and [American Housing Survey(AHS)](http://www.census.gov/programs-surveys/ahs.html). Enigma linked them together in [this work](https://github.com/enigma-io/ahs-acs).
- [National Fire Incident Reporting System](http://www.usfa.fema.gov/data/nfirs/) (NFIRS). 
	- There are lots of [documentation files](http://www.usfa.fema.gov/data/nfirs/support/documentation.html)
	- You can [order cd-rom](http://www.usfa.fema.gov/data/statistics/order_download_data.html) from The U.S. Fire Administration.
	- [FEMA website](https://www.fema.gov/media-library/resources-documents#{%22type%22:%5B%22DocumentContainerAsset%22%5D,%22sort%22:%22relevance%22,%22keywords%22:%22NFIRS%22}) have some NFIRS data to download directly.

		data year	| format
		------------|-------
		1999 ~ 2001 | csv
		2002 ~ 2009 | excel
		2010 ~ 2011 | dbf
	
		However, all excel file only have about half the whole dataset because Excel have 1,048,576 rows limit per worksheet.

		NFIRS recommend to analysis only with NFIRS 5.0 data. 2005 ~ 2009 have more than 95% in native 5.0, non-native 5.0 data were converted to 5.0. NFIRS upgraded to NFIRS 5.0 completely starting from 2009.
