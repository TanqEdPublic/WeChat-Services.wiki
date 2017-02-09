# Development Lab
_**Here we record our major decisions making, discuss development patters, reference learning material and more...**_  

## MongoDB installation guide and basic user for Windows 10

### Installation
* Download [installer] (https://www.mongodb.com/download-center?jmp=nav#community) and follow installation instructions
* Create directories as follows: `C:\data\db`.
MongoDB Engine will look for this directory to store your repositories.
* Install [Robomongo] (https://robomongo.org/) third party GUI tool to monitor your database with comfort 
* Create system variables pointing to bin directory to use MongoDB commands and shell from your favorite console.
   - Search Windows for 'system variables'
   - Click on Environment variables
   - Add new variable; give it a name MONGODB_HOME and value, typically: `C:\Program Files\MongoDB\Server\3.4`; click ok
   - Edit the Path/PATH variable by adding path to MongoDB bin directory like this: `%MONGODB_HOME%\bin`
   - Re-open all opened consoles and try to run following command: `mongo` or `mongo.exe`. If command is not recognized, try to follow the step above once again. 

### Know-How 

* [Not relevant to a project anymore] For InteliJ IDE in order to recognize MySQL exceptions, it is required to install JDBC library.   
Eclipse IDE Neon 2 comes together with this library.