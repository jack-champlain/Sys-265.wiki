I used postgresql, which is an open source container in conjunction with Pgadmin for the front end gui.

**Set up for install** 
* create a new directory using mkdir
* change into that directory using cd
* create a new file named docker-compose.yml

**configuring the docker-compose.yml**
**insert/copy this into your newly created docker-compose.yml file**
```
version: "3.8"
services:
  db:
    image: postgres
    container_name: local_pgdb
    restart: always
    ports:
      - "5432:5432"
    environment:
      POSTGRES_USER: user-name
      POSTGRES_PASSWORD: strong-password
    volumes:
      - local_pgdata:/var/lib/postgresql/data
  pgadmin:
    image: dpage/pgadmin4
    container_name: pgadmin4_container
    restart: always
    ports:
      - "8888:80"
    environment:
      PGADMIN_DEFAULT_EMAIL: user-name@domain-name.com
      PGADMIN_DEFAULT_PASSWORD: strong-password
    volumes:
      - pgadmin-data:/var/lib/pgadmin

volumes:
  local_pgdata:
  pgadmin-data:
```

Make sure to change the variables such as username, passwd, etc

**Run and access the database through pgadmin**
* After you edit the docker-compose.yml, run docker-compose up -d to run the config file which installs and configs pgadmin and postgresql
* navigate to hostname:port on a different system and sign in using the password and email inserted into the config file
* when you've signed in to pgadmin, right click on server and register
* go to connection and add the hostname/address, port, user which was set in config file and the password


***Create tables in Postgresql using PGAdmin**
* right click on the name of your database in PGAdmin
* go to query tool
* use the syntax shown in sources
* use the command to show the table
```
SELECT *
FROM (table name);
```








**Sources**
https://www.youtube.com/watch?v=DD7lYSc4EsY @ 12:13 for table creation syntax
https://www.youtube.com/watch?v=DD7lYSc4EsY @ 27:16 for table content manipulation
https://medium.com/@vishal.sharma./run-postgresql-and-pgadmin-using-docker-compose-34120618bcf9