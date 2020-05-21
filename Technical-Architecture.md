
![Architecture Diagram Image](https://github.com/Socion-Open-Source/PDA-WEB/blob/master/apps/program/static/images/Archietecture_diagram.png)
**API Gateway** : An API Gateway is a middleware layer that sits between API-based applications and computing clients in order to orchestrate common functionality and scalable, distributed architectures.

We have used kong as an api gateway for routing to the necessary  services based on the http url.

**Keycloak** : It is an identity and access management, here we have used keycloak authentication and to authorize the user and we have used mysql as a datastore, keycloak supports many other databases as a datastore such as PostgreSQL Oracle, mssql and mariadb.


**OpenSABER** : An open source software to rapidly build and deploy secure electronic registries with open APIs for authorized publishing and consented access.For our use case stored entity and attestation related record in OpenSABER using Neo4j as database.

**IAM**: It is one of the component where user authentication and user 


**Entity**:


**Session**:


**Analytics**: We have used Cleaver tap and Apache superset to run analytics on user telemetry data.

**Observability**: used ELK stack for search, process and visualize the data , prometheus for monitoring the application and visualizing the application and graphana one more monitoring and visualisation tool for the observability


**Other Services** : We have used AWS s3 for file storage like user profile pictures and attestations vimeo service for embedding the video player into the application and AWS SNS for sending notification to the user like sending sms, email and push notifications to user.
