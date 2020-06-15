## Prerequisites
* Java - 8+
* Git
* Docker
* Docker-compose
* Maven 3.1.1
* Keycloak - 4.7.0(Supported by our services)

Keycloak is an Open Source Identity and Access Management for modern Applications and Services. For more information about Keycloak visit the [Keycloak homepage](http://keycloak.org) and [Keycloak blog](http://blog.keycloak.org).

Keycloak Supports PostgreSQL, MySQL, Oracle, mssql and mariadb, Below is an example to setup the keycloak with PostgreSQL.

Note:  Use Keycloak - 4.7.0 to be supported by our services, Any recent version can run into some issues in our services.



## Running Keycloak Server
Create keycloak-postgres.yml file and copy paste the below code in the to yaml file.
```
version: '3'
volumes:
  postgres_data:
      driver: local
 
services:
  postgres:
      image: postgres
      volumes:
        - postgres_data:/var/lib/postgresql/data
      environment:
        POSTGRES_DB: keycloak
        POSTGRES_USER: keycloak
        POSTGRES_PASSWORD: password
  keycloak:
      image: quay.io/keycloak/keycloak:8.0.0
      environment:
        DB_VENDOR: POSTGRES
        DB_ADDR: postgres
        DB_DATABASE: keycloak
        DB_USER: keycloak
        DB_SCHEMA: public
        DB_PASSWORD: password
        KEYCLOAK_USER: admin
        KEYCLOAK_PASSWORD: Pa55w0rd
        # Uncomment the line below if you want to specify JDBC parameters. The parameter below is just an example, and it shouldn't be used in production without knowledge. It is highly recommended that you read the PostgreSQL JDBC driver documentation in order to use it.
        #JDBC_PARAMS: "ssl=true"
      ports:
        - 8080:8080
      depends_on:
        - postgres
```
Run the keycloak using docker compose.
```
docker-compose -f keycloak-postgres.yml up
```
To run the application background.
```
docker-compose -f keycloak-postgres.yml up -d
```
Open http://localhost:8080/auth and login as user 'admin' with password 'Pa55w0rd'.

To run keycloak with other databases like MySQL, Oracle, mssql and mariadb check [here](https://github.com/keycloak/keycloak-containers/tree/master/docker-compose-examples) and check the [Keycloak documentation](https://www.keycloak.org/documentation.html) for more information.
