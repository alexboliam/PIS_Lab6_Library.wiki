## Students' library PIS project
![Logo](https://i.ibb.co/Bw7vddN/logo-lab6.png)
### Main idea 
The main idea is creating the server for Students' library website with the following functionality.
***
### Development team
* Oleksandr Bolshoi
***
### API description
API description can be found here:
* [API](https://github.com/alexboliam/PIS_Lab6_Library/wiki/API-Description)
***
### Deployed project link
_currently offline_
* [Deplyed application](https://studentslibrarypis.azurewebsites.net)
***
### How to launch server
* [How to launch server instructions](https://github.com/alexboliam/PIS_Lab6_Library/wiki/How-to-lauch-project)
***
### User case diagram
Ukrainian and English versions can be found here:
* [Diagrams](https://github.com/alexboliam/PIS_Lab6_Library/wiki/Use-case-diagrams)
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
### Project structure
**Project implements Client-Server architecture**

**Aplication server implements 3-layer architecture:**
* Data access layer (DAL) - accessing data from database
    * Use MS SQL Server as database
    * Use Entity Framework Core as ORM
    * Implement Repository pattern for each entity from ORM
    * Implement Unit of Work pattern to 'pack' all repositories together for more handy access from BLL
* Business logic layer (BLL) - main business functionality
    * Implement main buiseness logic services
    * Use layer's own entity model to reduce cross-layer dependencies, models' map configuration is based in PL
    * Use dependency injection in services to reduce cross-layer dependencies
* Presentation layer (PL) - web api project, server's outer access point
    * Implement main API with controllers
    * Implement IoC containers, that configure dependecy injections on all lower layers
    * Configure mapping profiles for all lower layers
***
### Navigation
* [How to launch server](https://github.com/alexboliam/PIS_Lab6_Library/wiki/How-to-lauch-project)
* [API](https://github.com/alexboliam/PIS_Lab6_Library/wiki/API-Description)
* [Use Case diagrams](https://github.com/alexboliam/PIS_Lab6_Library/wiki/Use-case-diagrams)
* [Azure deploying](https://github.com/alexboliam/PIS_Lab6_Library/wiki/Azure-deploying)