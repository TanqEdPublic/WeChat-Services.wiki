# Development Lab
_**Here we record our major decisions making, discuss development patters, reference learning material and more...**_  

## MongoDB installation and basic user guide for Windows 10 / Mac OSX

### Installation instructions for W10
* Download [installer] (https://www.mongodb.com/download-center?jmp=nav#community) and follow installation instructions
* Create directories data and db: `C:\data\db`.
MongoDB Engine will look for this directories to store your repositories.
* Install [Robomongo] (https://robomongo.org/) third party GUI tool to monitor your database with comfort 
* Create system variables pointing to bin directory to use MongoDB commands and shell from your favorite console.
   - Search Windows for 'system variables'
   - Click on Environment variables
   - Add new variable; give it a name MONGODB_HOME and value, typically: `C:\Program Files\MongoDB\Server\3.4`; click ok
   - Edit the Path/PATH variable by adding path to MongoDB bin directory like this: `%MONGODB_HOME%\bin`
   - Close all opened consoles
   - Now we can run a server that listen for connections to database. Open console and type the following command: `mongod`.
If command is not recognized, check if environment variables set correctly, perform system reboot if needed. 
   - Re-open all opened consoles and try to run following command: `mongo` or `mongo.exe`. 

### Know-How 

* [Not relevant to a project anymore] For InteliJ IDE in order to recognize MySQL exceptions, it is required to install MySQL JDBC Connector.   
Eclipse IDE Neon 2 comes together with this library.