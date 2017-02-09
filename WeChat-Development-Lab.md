# Development Lab
_**Here we record our major decisions making, discuss development patters, reference learning material and more...**_  

## MongoDB installation and basic user guide for Windows 10 / Mac OSX

### Installation instructions for Win10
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

### Installation instructions for Mac OSX
***  Install MongoDB Community Edition with Homebrew
   - Update Homebrew’s package database
```bash
$brew update
```
   - Install MongoDB Binaries
```bash
$brew install mongodb
```
*** Install MongoDB Community Edition Manually
   - [Download] (https://www.mongodb.org/downloads) the binary files for the desired release of MongoDB
```bash
$curl -O https://fastdl.mongodb.org/osx/mongodb-osx-x86_64-3.4.2.tgz
```
   - Extract the files from the downloaded archive
```bash
$tar -zxvf mongodb-osx-x86_64-3.4.2.tgz
```
   - Copy the extracted archive to the target directory
```bash
$mkdir -p mongodb
```
```bash
$cp -R -n mongodb-osx-x86_64-3.4.2/ mongodb
```
   - Ensure the location of the binaries is in the PATH variable
```bash
$export PATH=<mongodb-install-directory>/bin:$PATH
```
*** Run MongoDB
   - Create the data directory
```bash
$mkdir -p /data/db
```
   - Set permissions for the data directory
   - Run MongoDB
```bash
$mongod
```

### Know-How 

* MAC OSX Error --> complains that there is no /data/db folder, click [solution](http://stackoverflow.com/questions/7948789/mongodb-mongod-complains-that-there-is-no-data-db-folder)
* [Not relevant to a project anymore] For InteliJ IDE in order to recognize MySQL exceptions, it is required to install [MySQL JDBC Connector](https://dev.mysql.com/downloads/connector/j/).   
Eclipse IDE Neon 2 comes together with this library.