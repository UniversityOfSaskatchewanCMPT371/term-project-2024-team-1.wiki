# Architecture overview
![image](https://github.com/UniversityOfSaskatchewanCMPT371/term-project-2024-team-1/assets/78398126/e9426602-4cc2-48dd-b317-91ab40df3e7a)

# Backend Architecture Layers

The backend architecture we decided to go with is the hexagonal architecture. We will have 3 layers:
### Adapter
* Concrete implementations of repo interfaces; Can be swapped out via dependency injections.
* So implementations of external dependencies/technologies (database, logging, etc.).
* Controllers & Handlers.
* Also often called ports. This layer is the entry/exit point of our entire application (not the layer, the actual service).

### Application
* Core Business Logic.
* Independent of external technologies used.
* Facades and services.

### Domain
* Repo Interfaces & other Interfaces
* Domain Objects, Entities, Models, DTOs, DAOs, factories, builders, etc.
* This layer contains the building blocks of our system

Using this architecture, it is imperative that you must make use of dependency injection and be comfortable with it.

# Server design
![image](https://github.com/UniversityOfSaskatchewanCMPT371/term-project-2024-team-1/assets/78398126/bdf8f537-63e1-4982-9453-a7b7da329c6f)



# Database

The database will be MySQL.

There will be a total of 5 tables. Arrows from one key to another denotes a foreign key relationship.

For example, in the User table, there is an arrow from User.clinic_id to VetClinics.id, this denotes the User.clinic_id is a foreign key to VetClinics.id.

Database schema design
![](https://cdn.discordapp.com/attachments/1206732037705306142/1213285748132814848/DB_schema_v3.jpg?ex=65f4eb68&is=65e27668&hm=31f957a6fe09f3ad510a97205d09b6421292d859f606bad1f7fa864cbb8077cc&)
