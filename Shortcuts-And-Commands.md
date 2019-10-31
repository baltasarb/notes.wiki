# Shortcuts and commands

# Table of contents

* [Bash](#bash)
* [Docker](#docker)
* [Google Chrome](#google-chrome)
* [Visual Studio 2019](#visual-studio-2019)
* [Visual Studio Code](#visual-studio-code)

## Bash
* List files: `ls`.
* List processes: `ps`.
* Pipe: `|`. This command feeds the output of a program to the input of another. For instance: `ls | head -3`.
* Open file inside the command line: `vi filename`.
* List reserved ports: `netsh interface ipv4 show excludedportrange protocol=tcp`.
* Create directory: `mkdir`.


## Docker  

### Commands
* Turn container on: `docker-compose up`.
* Turn container off: `docker-compose down`.
* List containers: `docker-compose ps`.

#### Command Flags
* Run in the background: `-d`. (daemon)

#### Errors
* bind: An attempt was made to access a socket in a way forbidden by its access permissions.
Go to the command line and check the current reserved tcp ports with the command: `netsh interface ipv4 show excludedportrange protocol=tcp`. Check the `docker-compose.yml` file that the service complaining is not configured witha port within a reserved range and change it if it is. Don't forget to change the configurations on Visual Studio if any.

### Google Chrome

#### Keyboard Shortcuts  
* Open new tab: `Ctrl` + `T`.
* Close current tab: `Ctrl` + `W`.
* Switch between tabs: `Ctrl` + `Tab` or `Ctrl` + `Shift` + `Tab`.

## Linux
* Super user do: `sudo`.
* Install new package: `apt-get install <package name>`.
## Node
*  

## Visual Studio 2019

### Keyboard Shortcuts  
* Comment block of code: `Ctrl + K, C`.
* Uncomment block of code: `Ctrl + K, U`.
* Go to previous cursor coordinates: `Ctrl` + `-`.
* Go to method's implementation: `Ctrl` + `F12`.
* Find all references: `Shift` + `F12`.
