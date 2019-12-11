## Students' library PIS project
![Logo](https://i.ibb.co/Bw7vddN/logo-lab6.png)
### Main idea 
The main idea is creating the server for Students' library website with the following functionality.
***
### Development team
* Oleksandr Bolshoi
***
### How to launch server
* * [How to launch server instructions](https://github.com/alexboliam/PIS_Lab6_Library/wiki/Launching-project)
***
### User case diagram
Ukrainian and English versions can be found here:
* [Diagrams](https://github.com/alexboliam/PIS_Lab6_Library/wiki/Diagrams)
***
### Basic functional requirements
* Managing library users
* Managing literature list of the library
* Managing usage of literature
* Ability to take a book *[1]
* Ability to return a book *[2]
* Ability to search for literature

_*[1] - take a book may mean student to get a serial number which allows you to take book from real library connected to this resource, moment you get a number specifies date of getting a book in your library card_

_*[2] - return a book may mean to verify your returning a book to real library connected to this resource, moment you verify returning specifies date of returning a book in your library card_
***
### Server structure
Server implements 3-tier architecture:
1. Data access layer (DAL) - accessing data from database
2. Business logic layer (BLL) - main business functionality
3. Presentation layer (PL) - web api project, server's outer access point
***
### Navigation
* [How to launch server](https://github.com/alexboliam/PIS_Lab6_Library/wiki/How-to-lauch-project)
* [Diagrams](https://github.com/alexboliam/PIS_Lab6_Library/wiki/Diagrams)
* [Azure deploying](https://github.com/alexboliam/PIS_Lab6_Library/wiki/Azure-deploying)