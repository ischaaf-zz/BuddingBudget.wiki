# Prerequisites

1. Install Node.js [here](https://nodejs.org/en/download/)  
2. Install MongoDB [here](https://www.mongodb.org/downloads#production)  
_Tutorial for MongoDB [here](https://docs.mongodb.org/manual/administration/install-community/)_

# Installation  
1. Clone the Repository  
`git clone https://github.com/ischaaf/BuddingBudget.git`  
`cd server/`  
2. Install dependencies  
`npm install`  
_you might have to install the client-sessions module manually_  
`nmp install client-sessions`  
3. Open `server.js`  
Depending on your environment you might have to configure a few things:  
To set the port to something other than 8081, change line `32`  
`var port = process.env.PORT || 8080;`  
to  
`var port = process.env.PORT || <desired_port>;`  
To change where the MongoDB instance is, change line `16`  
`mongoose.connect('mongodb://localhost:27017/');`  
to  
`mongoose.connect('mongodb://host:port');`  
4. Start the server  
Finally save and close `server.js` and run,  
`npm start`  