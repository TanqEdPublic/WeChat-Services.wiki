# Required tools for Eclipse & IntelliJ IDEA

## Installation lombok for Eclipse

* Download the [latest release](https://projectlombok.org/download.html) Lombok 
* Run _lombok.jar_ as a java app
```bash
$java -jar lombok.jar
```
* Then do not forget move lombok.jar to your project 

## Installation lombok for IntelliJ
- Using IDE built-in plugin system on Windows:
  - <kbd>File</kbd> > <kbd>Settings</kbd> > <kbd>Plugins</kbd> > <kbd>Browse repositories...</kbd> > <kbd>Search for "lombok"</kbd> > <kbd>Install Plugin</kbd>
- Using IDE built-in plugin system on MacOs:
  - <kbd>Preferences</kbd> > <kbd>Settings</kbd> > <kbd>Plugins</kbd> > <kbd>Browse repositories...</kbd> > <kbd>Search for "lombok"</kbd> > <kbd>Install Plugin</kbd>
- Manually:
  - Download the [latest release](https://projectlombok.org/download.html) and install it manually using <kbd>Preferences</kbd> > <kbd>Plugins</kbd> > <kbd>Install plugin from disk...</kbd>

Restart IDE.

## support MySQL Exceptions for IntelliJ
- Download [MySQL JDBC Connector](https://dev.mysql.com/downloads/connector/j/)
- <kbd>File</kbd> > <kbd>Project Structure</kbd> > <kbd>library</kbd> > <kbd>+</kbd> > +mysql-connector-java.jar > <kbd>ok</kbd>