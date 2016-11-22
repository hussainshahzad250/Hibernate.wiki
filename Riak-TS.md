## INTERACTION OF RIAK TS USING REST API CLIENT (LIKE POSTMAN)

#### Creating Table in Riak TS > 

curl -XPOST http://localhost:8098/ts/v1/query --data "CREATE TABLE `Person` (state VARCHAR NOT NULL, city VARCHAR NOT NULL, time TIMESTAMP NOT NULL, weather VARCHAR NOT NULL, temperature DOUBLE, PRIMARY KEY ((state, city, QUANTUM(time, 15, 'm')), state, city, time))"


### INSERTING DATA USING `POST`

curl -XPOST http://localhost:8098/ts/v1/tables/`Person`/keys --data  '[{"state":"Florida","city":"Miami","time":1234567,"weather":"hot","temperature":23.5},{"state":"Illinois","city":"Chicago","time":1234568,"weather":"windy","temperature":19.8}]'


### GETTING DATA USING 

##### Using `POST`

curl -XPOST http://localhost:8098/ts/v1/query --data "SELECT * FROM `Person` WHERE state = 'Illinois' AND city = 'Chicago' AND time >= 1200000 and time <= 1500000";


#### Using `GET`

curl -X GET http://localhost:8098/ts/v1/tables/`Person`/keys/state/Illinois/city/Chicago/time/1234568


