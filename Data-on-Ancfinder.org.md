Previously ancfinder.org retrieved data by scraping the webpages of ANCs and their commissioners. Because websites change over time and links become broken we moved toward retrieving data from opendata.dc.org.

## Data sets we collect
**Note** for some of the following links you must replace the text "{0}" with a value to complete the query.
### JSON
* Wards: [[query](https://maps2.dcgis.dc.gov/dcgis/rest/services/DCGIS_DATA/Administrative_Other_Boundaries_WebMercator/MapServer/31/query?where=1%3D1&outFields=WARD,NAME,REP_NAME,WEB_URL,REP_PHONE,REP_EMAIL,REP_OFFICE,WARD_ID&returnGeometry=false&returnDistinctValues=true&outSR=4326&f=json)]
* ANCs: [[query](https://maps2.dcgis.dc.gov/dcgis/rest/services/DCGIS_DATA/Administrative_Other_Boundaries_WebMercator/MapServer/1/query?where=&text=%25{0}%25&outFields=ANC_ID,WEB_URL,NAME&returnGeometry=false&outSR=4326&f=json)]
* SMD by ANC: [[query](https://maps2.dcgis.dc.gov/dcgis/rest/services/DCGIS_DATA/Administrative_Other_Boundaries_WebMercator/MapServer/21/query?where=ANC_ID%3D%27{0}%27&outFields=SMD_ID,ANC_ID,NAME,CHAIR,REP_NAME,LAST_NAME,FIRST_NAME,ADDRESS,ZIP,EMAIL,WEB_URL,PHONE&returnGeometry=false&outSR=4326&f=json)]
* ABRA by SMD: [[query](https://maps2.dcgis.dc.gov/dcgis/rest/services/DCGIS_DATA/Business_and_Economic_Development_WebMercator/MapServer/5/query?where=UPPER(SMD)%20like%20%27%25{0}%25%27&outFields=LICENSE,APPLICANT,ADDRESS,STATUS,WARD,ZIPCODE,SMD,ANC,TRADE_NAME,CLASS,ADDRID,X,Y,TYPE&outSR=4326&f=json)]
* Building Permits by SMD: [[query](https://maps2.dcgis.dc.gov/dcgis/rest/services/FEEDS/DCRA/MapServer/9/query?where=UPPER(SMD)%20like%20'%25{0}%25'&outFields=PERMIT_ID,PERMIT_TYPE_NAME,PERMIT_SUBTYPE_NAME,PERMIT_CATEGORY_NAME,APPLICATION_STATUS_NAME,FULL_ADDRESS,ZONING,PERMIT_APPLICANT,OWNER_NAME,LATITUDE,LONGITUDE,XCOORD,YCOORD,ZIPCODE,WARD,ANC,SMD&outSR=4326&f=json)]
* Statistics about 311 requests
* Crime incidents from 2013: [csv]
* Historical data about commissioners: [csv]