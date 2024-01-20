# Architecture overview
![image](https://github.com/UniversityOfSaskatchewanCMPT371/term-project-2024-team-1/assets/78398126/e9426602-4cc2-48dd-b317-91ab40df3e7a)

# Backend Architecture Layers

The backend architecture we decided to go with is the hexagonal architecture. We will have 3 layers:
### Adapter
* Concrete implementations of repo interfaces; Can be swapped out via dependency injections
* Controllers & Handlers

### Application
* Business Logic
* Facades

### Domain
* Repo Interfaces & other Interfaces
* Domain Objects

Server design
![image](https://github.com/UniversityOfSaskatchewanCMPT371/term-project-2024-team-1/assets/78398126/bdf8f537-63e1-4982-9453-a7b7da329c6f)



# Database

The database will be MySQL.
Please reference the diagram for the tables

Database design
![image](https://github.com/UniversityOfSaskatchewanCMPT371/term-project-2024-team-1/assets/78398126/381917fd-b92a-4e3f-bfaf-d46c86d410e3)
