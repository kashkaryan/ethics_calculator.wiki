It is very important to install MongoDB first before doing any coding with databases and MongoDB. This is a quick guide on how to set up MongoDB and other technologies:

# Local Version (optional)
**Installing MongoDB:** <br />
Further details are on this page: https://docs.mongodb.com/manual/installation/ <br />
For Mac Users:
1. Make sure to have brew installed
2. To check for brew, open terminal and type `brew`, if a long list of help commands pops up, then brew is installed
3. To install brew check this page: https://brew.sh/ 
4. Run the 1st command: `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"`
5. Now to install MongoDB, run 
```
 brew tap mongodb/brew
 brew install mongodb-community@4.4
```
6. To start MongoDB run `brew services start mongodb-community@4.4` (must run this command every time to use the DB)
7. To shut down MongoDB run `brew services stop mongodb-community@4.4`

For Windows Users: https://docs.mongodb.com/manual/tutorial/install-mongodb-on-windows/

**Installing Robot3T:** <br />
This tool allows you to see the table instances just like DB Browser for SQLite
1. Go to https://robomongo.org/download
2. Click on "Download Robo 3T" no need to download Studio 3T
3. Once Robo3T is downloaded click on the computer icon and "MongoDB Connections" should pop up
4. Click "Create" to create a new connection (you only need to create 1 connection and could have multiple DBs on that)
5. Make sure the type is "Direct Connection", Address: localhost and port is 27017, and Name doesn't matter
6. Click save and make sure it shows on the "MongoDB Connections" pop up
7. Make sure to run `brew services start mongodb-community@4.4` or else when you try to press "Connect" you will get a network error
8. Click on "New Connection" or title of your connection and then click "Connect"

# Must Have
**Postman:** <br />
This tool is to manually test the HTTP requests to the server and see how the JSON data is returned back. Can install Postman via this link: https://www.postman.com/downloads/ no need to create an account.

**MongoDB Atlas** <br />
To use the online DB cloud, first, create an account and let Jason know to add you to the project. There will be two: one for deployment and another for testing purposes <br />
Atlas Account: ethicsteam <br />
Atlas Password: Sb6PHZm7tv7YDC5n <br />
Atlas dbname: ethics-app <br />

Below is an example code of how to connect the MongoDB in Node.js
```
const { MongoClient } = require('mongodb');
const uri = "mongodb+srv://<atlas account>:<password>@cluster0.nxjub.mongodb.net/<dbname>?retryWrites=true&w=majority";
const client = new MongoClient(uri, { useNewUrlParser: true, useUnifiedTopology: true });
client.connect(err => {
  const collection = client.db("test").collection("devices");
  // perform actions on the collection object
  client.close();
});
```

**MongoDB Compass** <br />
This is a computer application of MongoDB Atlas. It has a great UI and easy import of CSV files. After setting up MongoDB Atlas, you can connect to the cloud DB in MongoDB Compass! Can install MongoDB Compass via this link: https://www.mongodb.com/try/download/compass