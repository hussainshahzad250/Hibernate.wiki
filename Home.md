# Welcome to the RIAK KV wiki!

## Riak KV Interaction Using Command-wise as well as Using Rest API

1.  **USING COMMAND LINE**
----------------------------------

**1.  FOR INSERTING DATA INTO RIAK BUCKET USING  `PUT` (In PUT Request we have to provide key )**

`Syntax:` curl -XPUT http://localhost:8098/buckets/**bucket_name**/keys/**key_name** -H "Content-Type: text/plain" -d "hello"


` Example: ` curl -XPUT http://localhost:8098/buckets/**bucket_name**/keys/**key_name** -H "`Content-Type: text/plain`" -d "hello" 

curl -v -X PUT http://localhost:8098/buckets/**bucket_name**/keys/**key_name** -H "`Content-Type: application/json`" -d '{"Name":"Your_name","text":"This is text."}'



**2. FOR INSERTING DATA INTO RIAK BUCKET USING ` POST ` (In POST Request Riak KV Creates Unique key for all records**)

curl -v -X POST http://localhost:8098/buckets/bucket/keys -H "`Content-Type: application/json`" -d '{"title":"Books","author":"Kalam","text":"Sample Code"}'


**3. FOR GETTING RECORD FROM RIAK KV FROM BUCKET USING ` GET`**

 curl -v -X GET http://localhost:8098/buckets/**bucket_name**/keys/**key_name**

**FOR LISTING ALL BUCKETS FROM RIAK KV**

curl -v -X GET http://localhost:8098/buckets?buckets=true

**FOR LISTING ALL KEYS FROM RIAK KV**

curl -v -X GET http://localhost:8098/buckets/**bucket_name**/keys?keys=true


` FOR SREAM VALUE :  ` curl -v -X GET http://localhost:8098/buckets/**bucket_name**/keys?keys=stream



### 2.  QUERY CAN BE USED IN POSTMAN BY USING URL AND BODY CONTENT and Content-Type

`  Try By yourself`







