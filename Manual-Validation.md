# API Version 0.3.1

Testing the Proof of concept functionality with the python clients against the back ends of version 0.3.1.

| Clients v / Back Ends >  | EODC | EURAC | GEE | R Back End | VITO | Mundialis |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
|  JS | Not Available  | Only synchronous Job | Works | filter_bbox issue | ToDo  | Not Available |
|  Python | Not Available  | Only synchronous Job  | Works  | filter_bbox issue |  Only synchronous Job | Not Available |
|  R | Not Available  | Only synchronous Job  | ToDo  | filter_bbox issue  | ToDo  | Not Available |

The Following things are getting tested: 
* Get Capabilities
  * Get Version
  * List Features
  * Get Currency
  * List (billing) Plans
* Get Collections
* Get detailed information about a collection
* Get Processes
* Create PoC Process Graph
  * Get Collection  
  * Filter bbox
  * Filter daterange
  * NDVI
  * Min / Max time   
* Job Management
  * Create Job (POST /jobs)
  * Start Job (POST /jobs/<job_id>/results)
  * Get Job Results (GET /jobs/<job_id>/results)
