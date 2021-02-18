![Application Architecture Diagram](https://github.com/jodiefostersarmy/T4A2/blob/main/docs/database/aad-3.jpg?raw=true)

## [1] User
- This will be the interface that the user interacts with directly, like sign-in, search, and CRUD functionality. This would happen through a web browser.

## [2] Internet Gateway
- Allows our instances inside the VPC to have internet access via Network Access Translation (NAT). It will also forward any external data being received to the correct subnet. Essentially provides public access to our instances in the VPC.

## [3] EC2 Instance
- The EC2 instance holds a Docker container that runs our Flask application and uses Jinja2 as its templating engine for the front-end. The SQL-Alchemy ORM is used to write queries to communicate with the Postgres DB and also helps to sanitize user input before creating queries to the DB.

## [4] Bastion Box
- This instance handles connection into the private subnet to retrieve/alter information from Postgres database via SSH agent-forwarding to provide extra security and hardening of the database.

## [5] Postgres Server Database
- The database will be hosted on a t2.micro EC2 instance using a Ubuntu 20.04 server with 8GB of storage. It will hold both user information and definitions.

## [6] Third-Party API
- The app in the EC2 will make a call to the external API at dictionaryapi.com if the definition is not found int he local database first. The return data is sent to the Internet Gateway [2], which will then be sent to the EC2 application that will template the UI for the User on the front-end. Return data is sent to the Internet Gateway, where it will be forwarded to the correct IP address within the VPC.

## [7] NAT Gateway
- The Network Address Translation allows our Postgres Server on the EC2 instance in the private subnet to talk with the internet. This happens by the request to the internet gateway attached to the VPC, and the NAT gateway will send back the information to the correct private IP address via the gateway.

## [8] Amazon Route 53
- Route 53 is a Domain Name Server web service that translates the URL link provided by the user and retrieves the IP address. This is handy with AWS as it can connect to specific AWS services like EC2 instances.