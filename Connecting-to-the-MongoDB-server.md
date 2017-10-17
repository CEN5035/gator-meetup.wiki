# Connecting to the MongoDB server  

To connect to the MongoDB server, you can use the below URI:  

    mongodb://<USERNAME>:<PASSWORD>@cluster0-shard-00-00-snmsy.mongodb.net:27017,cluster0-shard-00-01-snmsy.mongodb.net:27017,cluster0-shard-00-02-snmsy.mongodb.net:27017/test?ssl=true&replicaSet=Cluster0-shard-0&authSource=admin
Note: replace the username and password field.  
### Connecting with Node.Js  
The below link contains an example on how to connect to the db using Node.Js  
   https://docs.atlas.mongodb.com/driver-connection/?_ga=2.209021013.630135486.1508200572-1866422487.1506116199#node-js-driver-example  
### Configuring the parameters  
A detailed list of all configurable connection parameters are available here  
   https://docs.atlas.mongodb.com/compass-connection/?_ga=2.41567973.630135486.1508200572-1866422487.1506116199#enter-connection-details-manually

# Using the MongoDB Compass GUI client  
For viewing/editing the database the MongoDB Compass GUI client can be used. The client can be downloaded from the below location  
    https://www.mongodb.com/download-center?jmp=nav#compass  
  
### Configuring the Compass client  
To configure compass, you can refer the below link  
    https://docs.atlas.mongodb.com/compass-connection/?_ga=2.41567973.630135486.1508200572-1866422487.1506116199#select-connect-with-mongodb-compass  
Note: Only the host-name, user-name & password are mandatory

