# Docker-compose
[Docker-compose Seite](https://docs.docker.com/compose/)

**docker-compose up** 
> startet alle dienste 

**docker-compose build** 
> baut alle dienste 


**docker-compose up mongo** 
> startet den dienst mongo

**docker-compose build mongo** 
> baut das image für den dienst mongo

**docker compose startet nicht wegen image**
> sudo systemctl stop docker-<hash>.scope beendet das image und dann geht wieder docker compose up