## Prerequisites
* Java - 8+
* Git
* Gradle
## Installation
A step by step process to get a development environment up and running.

Get the application from the git repository.
``` 
git clone https://github.com/Socion-PDA/PDA-ENTITY.git
cd PDA-ENTITY
``` 
## Configuration
Copy the below list of configuration and add it to application.properties file, insert the values with proper configuration details.
```
server.port=9092
hibernate.dialect=org.hibernate.dialect.MySQLDialect
 
#aws s3 Configuration
aws-accesskey=
aws-secretkey=
aws-s3-bucket-name=socion-prod
aws-s3-url=https://socion-prod.s3.amazonaws.com/
aws-region=ap-south-1
aws-qrcode=https://pda.socion.io/attestation/

#Encryption Values 
salt-value=
iv-value=
secret-key=
key-size=128
iteration-count=1000
 
#Database Configuration
spring.jpa.database=POSTGRESQL
spring.datasource.platform=postgres
spring.datasource.url=jdbc:postgresql://loalchost:5432/acdc_entity
spring.datasource.username=
spring.datasource.password=
spring.jpa.show-sql=true
spring.jpa.generate-ddl=true
spring.jpa.hibernate.ddl-auto=update
spring.jpa.properties.hibernate.jdbc.lob.non_contextual_creation=true
 
#Application Base url
iam-baseurl=http://localhost:9090/user/
 
spring.servlet.multipart.enabled=true
# Threshold after which files are written to disk.
spring.servlet.multipart.file-size-threshold=2KB
# Max file size.
spring.servlet.multipart.max-file-size=500MB
# Max Request Size
spring.servlet.multipart.max-request-size=550MB
spring.main.allow-bean-definition-overriding=true
 
#Log Module
log.location= 
org.springframework.boot.logging.LoggingSystem=none
management.endpoints.web.exposure.include=prometheus
org.springframework.boot.logging.LoggingSystem=none
 
file-folder-path=PDA-ENTITY/src/main/resources/templates/
member-attestation-template-path=PDA-ENTITY/src/main/resources/templates/MemberAttestation.html
trainee-attestation-template-path=PDA-ENTITY/src/main/resources/templates/TraineeAttestation.html
profile-front-template-path=PDA-ENTITY/src/main/resources/templates/ProfileFrontTemplate.html

```
## Starting Service
After adding the necessary configuration now let us run the service.
### Using Docker
``` 
docker build -t <servicename>:<versionname> . #update version in docker-compose file
docker compose up -d
``` 
### Using jar file
``` 
gradle clean build
java -jar build/libs/<name of  the  jar file> 
``` 
Now we can check the application on the localhost and the port 9092 defined in application.properties file can even access Swagger API document
at http://localhost:9092/swagger-ui.html
