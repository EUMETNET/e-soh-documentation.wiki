## How to get started

Until further notice all data that goes trough E-soh should be uploaded by a national Met service (NMS).

### Whitelisiting your Public IP
Access control is done by whitelisting the ingest API endpoint. This is done by the E-soh management team. For your NMS to be whitelisted, please send your public IP (preferably a test server, and one where your system will be running), the name of your NMS and the name of your technical kontact point to [support-eumetnet-esoh@met.no](mailto:support-eumetnet-esoh@met.no). You will be alerted when this is taken care of.

### Access API reference documentation
https://observations.meteogate.eu/ingest/docs is the API referance documentation for uploading observations. 

### Choose format to ingest
E-soh ingest supports two different formats. The widely supported BUFR format and a newly developed json format that is aligned with the json formating used in WIS2.0, for publishing messages via MQTT.

Choose the one that fits your needs best.  

### INGESTING BUFR

Both hourly observations as sent to GTS and additional subhourly data can be uploaded using the same method. Expand the bufr field in the API reference documentation, and press try it out. 

If you want your message to be distributed to WIS 2.0. Confirm this by setting publishWIS2=true. Otherwise your data will only be visible trough the open E-soh OGC-API EDR api, and the public mqtt que.
Browse for a bufr file on your on your computer and press "Execute"

* Upload example
Use any standard tool for uploading your json structure. In our examples we use curl. This works.
    
`curl -X 'POST' 'https://observations.meteogate.eu/ingest/bufr?publishWIS2=false' -H 'accept: application/json' -H 'Content-Type: multipart/form-data' -F 'files=@TEST.bufr'`

The bufr file will be uploaded, all needed metadata will be extracted and stored in the storage backend of E-soh. 
This step should be made automatic in your production line. We do not recommend to upload all your files manually.   


Your data will be publisched to WIS2.0, both as hourly CORE data and as singe observations trough RECOMENDED
`ADD LINK TO CENTER-ID and TOPIC `


Your ingested data is now ready to be requested by the OGC-API EDR https://observations.meteogate.eu/docs 



### INGESTING JSON 

* Build and validate your ingest string against the json schemas using https://observations.meteogate.eu/ingest/docs#/default/post_json_json_post 
* Build your system for uploading data. 
* Use a json validator to ensure that the json is valid.

* Upload
Use any standard tool for uploading your json structure. In our examples we use curl. This works.

* Do I find my data in the OGC-API EDR
The bufr file will be uploaded, all needed metadata will be extracted and stored in the storage backend of E-soh. Ready to be requested by the OGC-API EDR. https://observations.meteogate.eu/docs 
