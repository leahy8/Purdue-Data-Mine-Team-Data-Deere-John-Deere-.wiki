### Introduction
Postman is a tool that allows us to make API requests without the need for code. Currently, we are just using it for [NOAA's web API v2](https://www.ncdc.noaa.gov/cdo-web/webservices/v2#gettingStarted), but this can easily be used for other API's as needed. At a high level, we are requesting information from NOAA through an HTTP GET request (this is the same request that occurs when you go to load a webpage) and expect a JSON file in return. While GET requests to load a website return HTML, the requests to the NOAA API return the information we need already organized in the JSON file. 

_Why do we need Postman if we can make GET requests through the browser?_<br>
In order to use the NOAA API, a token must be sent along in the request. This is not easily done through any particular browser. In addition, Postman provides a way to organize, store, and share our requests with eachother.
  
 ### Setting up the token
To send any request, the token must be specified in the `Headers` tab. To do this, navigate to the `Headers` tab and then create a new key value pair. The key is "`token`" and the value is your individual token. An example looks like below

| Key        | Value           |
| ------------- |:-------------:|
| token      | Hfehsfjdalkfje |

This process must be repeated every time you create a new request.

 ### Determining which endpoint to access
Now that the token has been set, an endpoint needs to be chosen. This is the section of the NOAA database that you would like to access. As seen in the [NOAA documentation](https://www.ncdc.noaa.gov/cdo-web/webservices/v2#gettingStarted), the base url to access the NOAA api is <br>
`https://www.ncdc.noaa.gov/cdo-web/api/v2/{endpoint}`<br>
where `{endpoint}` is one of the endpoints listed below. This list is also found in NOAA's documentation.

| Endpoint | Description|
| -------- | :----------:|
|[/datasets](https://www.ncdc.noaa.gov/cdo-web/webservices/v2)| A dataset is the primary grouping for data at NCDC. |
|[/datacategories](https://www.ncdc.noaa.gov/cdo-web/webservices/v2) | A data category is a general type of data used to group similar data types. |
|[/datatypes](https://www.ncdc.noaa.gov/cdo-web/webservices/v2) | A data type is a specific type of data that is often unique to a dataset. |
|[/locationcategories](https://www.ncdc.noaa.gov/cdo-web/webservices/v2) | A location category is a grouping of similar locations. |
|[/locations](https://www.ncdc.noaa.gov/cdo-web/webservices/v2) | A location is a geopolitical entity. |
|[/stations](https://www.ncdc.noaa.gov/cdo-web/webservices/v2) | A station is a any weather observing platform where data is recorded.|
|[/data](https://www.ncdc.noaa.gov/cdo-web/webservices/v2) | A datum is an observed value along with any ancillary attributes at a specific place and time.|

These use cases are a bit abstract for my taste. From what I've experimented with so far, these are my use cases for each endpoint: <br>
* Used `/stations` to find a station I wanted to test
* Used `/datasets` to find the the available datasets for that station
* Used `/data` to find particular data (such as Daily or Yearly Summaries) for that data station

So how did I use these endpoints?

 ### Defining Params
After an endpoint has been selected, the wiki page for that endpoint (available via the links above) should be analyzed so that the query is most effective in finding relevant results. For example, lets say I wanted to find stations in Michigan. If I query <br>
`https://www.ncdc.noaa.gov/cdo-web/api/v2/stations` <br>
then I will receive stations all over the United States. However, if I use the following instead, <br>
`https://www.ncdc.noaa.gov/cdo-web/api/v2/stations?locationid=FIPS:26` <br>
then I will get stations only in Michigan. <br><br>Whats the difference in these requests? ->
`?locationid=FIPS:26` <br>
To break this down, anything after the `?` is a parameter. You can imagine the request going to the same "web page" but with different specifications to look for. In this case, we are saying to look for a `locationid` equal to `FIPS:26` which happens to be state of Michigan. I found the correct code using [this sheet](https://census.gov/geographies/reference-files/2016/demo/popest/2016-fips.html). <br><br>

With Postman, we do not have to worry about following the syntax above. The program will take care of the formatting itself. In order to set the `locationid` equal to `FIPS:26` using Postman, we navigate to the `Params` tab and then input `locationid` as the key and `FIPS:26` as the value. In a tabular format it should looks as follows

| Key        | Value           |
| ------------- |:-------------:|
| locationid      | FIPS:26 |

Lets say I wanted to look for 10 stations in Michigan with data between the 2002 and 2011. My `Params` should look like this

| Key        | Value           |
| ------------- |:-------------:|
| locationid      | FIPS:26 |
| limit      | 10 |
| enddate      | 2011-01-01 |
| startdate      | 2002-01-01 |

Postman automatically converts this into the url <br>
`https://www.ncdc.noaa.gov/cdo-web/api/v2/stations?locationid=FIPS:26&limit=10&enddate=2011-01-01&startdate=2002-01-01` <br>
One important parameter to note is the limit parameter, which defaults to 25. In order to get more data, you need to manually increase this. However, keep in mind that the maximum value it can be is 1000.

 ### Running the request
Now that the parameters and headers have successfully been set, all you have to do to run the requests is click `Send`. The results will display in the bottom half of the screen. If it is a success, you should see JSON displayed. If that is the case, click the `Save Response` drop down menu and then `Save to a file` in order to download the data as a json file. Using an online converter this data can be converted into a csv file which is how we are currently reading the data. There is a library in R to read JSON directly, but that is something to explore at another time. <br><br>
If the request fails or returns an empty table (`{}`), **read the error code**.
* Most of the time you will need to change your parameters
* If it is a `500 internal server error`, it is not your fault. My guess is that the requests are being throttled. Usually if you wait ~10-15 minutes the error will go away

 ### Examples
* `https://www.ncdc.noaa.gov/cdo-web/api/v2/stations?locationid=FIPS:26&limit=1000&enddate=2011-01-01&startdate=2002-01-01` -> Get 1000 stations in Michigan between 2002 and 2011
* `https://www.ncdc.noaa.gov/cdo-web/api/v2/datasets?stationid=GHCND:USC00202631` -> Get information on a station in Essexville, MI
* `https://www.ncdc.noaa.gov/cdo-web/api/v2/data?stationid=GHCND:USC00202631&datasetid=GSOY&startdate=2002-01-01&enddate=2011-01-31&limit=1000` -> Get yearly summaries from the station in Essexville, MI 
* `https://www.ncdc.noaa.gov/cdo-web/api/v2/data?stationid=GHCND:USC00202631&datasetid=GHCND&startdate=2010-01-01&enddate=2010-12-31` -> Get daily summaries from the station is Essexville, MI