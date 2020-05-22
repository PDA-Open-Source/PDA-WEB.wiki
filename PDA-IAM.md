## Prerequisites
* Java - 8+
* Git
* Gradle
## Installation
A step by step process to get a development environment up and running.

Get the application from the git repository.
```
git clone https://github.com/PDA-Open-Source/PDA-IAM.git
cd PDA-IAM

```
## Configuration
Copy the below list of configuration and add it to application.properties file, insert the values with proper configuration details.
```
#Keycloak Configuration
keycloak.principal-attribute=""
keycloak.auth-server-url="Replace with auth url"
keycloak.realm=""
keycloak-client-id=""
keycloak.credentials.secret=""
keycloak.resource=account
keycloak.bearer-only = true
 
#Auth Grant Type
client.granttype=password
admin-user-username=""
admin-user-password=""

#SpringBoot Setting
spring.main.allow-bean-definition-overriding=true
server.port=9090
server.url=http://localhost:9090/
	
#PDA Notification or session service and entity service url
notification.server.url=""
entity.server.url=""
 
#Registry Configuration
registry-base-url=""
 
#redis
spring.cache.type=redis
spring.redis.host=localhost
spring.redis.port=6379
spring.cache.redis.profile.ttl=300000
spring.cache.redis.keycloak.ttl=100
 
#encrypt/decrypt values
salt-value=""
iv-value=""
secret-key=""
key-size=128
iteration-count=1000
	
#Logging Configuration
logging.level.root=info
log.location=""
 
#Email SMTP configuration
mail-smtp-auth=mail.smtp.auth
mail-smtp-starttls-enable=mail.smtp.starttls.enable
mail-smtp-host=mail.smtp.host
smtp-gmail-com=smtp.gmail.com
mail-smtp-port=mail.smtp.port
port=587
sourcemailid=""
sourceemailpassword=""
 
#Reset password configuration 
subject-reset-pwd=confirmation for reset password
email-content-reset-pwd=you successfully change your password please login with new password
 
#Verify email and create registry entry
subject-for-sign-up=Welcome to Learning platform
email-content-for-sign-up=Please Click on this link to complete your registration
register-url-text=Complete Registration
link-expiration-time-text=This link will expire in 12 hours
link-expiration-time=720
 
#Email verification for password update
subject-for-email-udpate= PDA - Verify your email address
email-content-for-email-update=You have requested for email updation. Please click here to complete the process.
email-update-url-text=Update Email
 
#AWS s3 Configuration
aws-accesskey=""
aws-secretkey=""
aws-s3-bucket-name=""
aws-s3-url=""
aws-region=""
	
#App Version Configuration
AppversionIosParticipantForced=1.1.0
AppversionIosTrainerForced=1.2.0
AppVersionAndroidParticipantForced=1.0.1
AppVesionAndroidTrainerForced=2.0.1.4
AppversionIosParticipantReco=1.5.0
AppversionIosTrainerReco=1.6.0
AppVersionAndroidParticipantReco=1.7.0
AppVesionAndroidTrainerReco=1.8.0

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
Now we can check the application on the localhost and the port 9090 defined in application.properties file can access Swagger API document
at http://localhost:9090/swagger-ui.html
