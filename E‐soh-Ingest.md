### How to get started
* Whitelisiting your Public IP
Until further notice all data that goes trough E-soh should be uploaded by a national Met service (NMS).Access control is done by whitelisting the ingest API endpoint. This is done by the E-soh management team. For your NMS to be whitelisted, please send your public IP, the name of your NMS and the name of your technical kontact point to [support-eumetnet-esoh@met.no](mailto:support-eumetnet-esoh@met.no). You will be alerted when this is taken care of.

* Access API reference 
https://observations.meteogate.eu/ingest/docs is the API referance documentation for uploading observations. 

* Choose format to ingest
E-soh ingest supports two different formats. The vidly suppoerted bufr fomrmat and a newly developed json format that is aligned with the WIS2.0 format that is used for publishing messages via MQTT.

Choose the one that fits your needs best.  


* Build and validate your ingest
Build your system for uploading data. Use a json validator to ensure that the file is valid.

 
* Upload
Use any standard tool for uploading your json structure. In our examples we use curl. This works.

* Do I find my data in the OGC-API EDR
https://observations.meteogate.eu/docs