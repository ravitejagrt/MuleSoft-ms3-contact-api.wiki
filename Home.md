Welcome to the ms3-contact-api wiki!

This is the MuleSoft application that exposes Rest APIs on the MySql database. The MySql database details can be found in the .sql file in the main/resource folder of the repository. Execute the commands in the SQL file in the MySQL database for the APIs to work without any error.

The following are the APIs that are exposed using MuleSoft.
* /employee
* /identification
* /identification/{id}/address
* /identification/{id}/communication

[API Console](https://northcentralus1-mediap.svc.ms/transform/thumbnail?provider=spo&inputFormat=png&cs=fFNQTw&docid=https%3A%2F%2Fpaceuniversity-my.sharepoint.com%3A443%2F_api%2Fv2.0%2Fdrives%2Fb!G4MZo_O4NEWy4K3vDc_Vma2Zg58lt9tEmcaGt4vZPoG_bhBYmJNjQ4QQgDM4rQIW%2Fitems%2F01NKJ33BNARITXHNT4WZALRTR5OTISC3R4%3Fversion%3DPublished&encodeFailures=1&ctag=%22c%3A%7B73278AA0-7CB6-40B6-B8CE-3D74D1216E3C%7D%2C2%22&srcWidth=&srcHeight=&width=1920&height=893&action=Access)

![MS3-Contacts API  console](https://user-images.githubusercontent.com/13673842/74891070-e229c280-5353-11ea-8065-c6efe176e18b.png)

The request sample datasets for the APIs can be found in the main/api/examples folder. All the request for the APIs are in json format.

After deploying the application successfully the sample datasets can be found in the API console as well.

### Implementation
* API kit router and flows for each resource method are defined in the api.xml file
* All the implementation to the APIs are defined in the ms3-api-implementation.xml file
* All the common loggings and its flows are defined in the common-loggins.xml file
* All error and exceptions are being handled using global exception strategy and defined in the common-exception-handling.xml file. 
* All external systems configurations are seperated XML file called global configuration.


### Logging
There are different stages of logging followed in this application. The following are the stages ENTRY, PROCESSING, EXIT, CALL-ENTRY, CALL-EXIT.
ENTRY: this log happens whenever there is request to any of the APIs
PROCESSING: this log happens when there is processing in the flow
CALL-ENTRY: this log happens before making any call to the external system like a db call or http request to 3rd party API
CALL-EXIT: this log is after getting response from the external system
EXIT: this log happens at the end of the flow

### Database
The database structure is as follows:
* database name : db
* Tables: identification, address, communication
* Identification table columns:
  * emp_id - _INT_
  * first_name - _VARCHAR_
  * last_name - _VARCHAR_
  * dob - _DATE_
  * gender - _VARCHAR_
  * title - _VARCHAR_
* Address table columns:
  * add_id - _INT_
  * emp_id - _INT_
  * address_type - _VARCHAR_
  * number - _INT_
  * street - _VARCHAR_
  * unit - _VARCHAR_
  * city - _VARCHAR_
  * state - _VARCHAR_
  * zipcode - _VARCHAR_
* Communication table columns:
  * comm_id - _INT_
  * emp_id - _INT_
  * type - _VARCHAR_
  * value - _VARCHAR_
  * preferred - _VARCHAR_

