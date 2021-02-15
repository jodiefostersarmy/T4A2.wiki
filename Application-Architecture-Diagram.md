![Application Architecture Diagram](https://github.com/jodiefostersarmy/T4A2/blob/main/docs/database/aad-2.jpg?raw=true)

## [1] User
- This will be the interface that the user interacts with directly, like sign-in, search, and CRUD functionality.

## [2] Internet Gateway
- Allows our instances inside the VPC to have internet access via Network Access Translation (NAT). It will also forward any external data being received to the correct subnet.

## [3] EC2 Instance
- The EC2 instance holds a Docker container that runs our Flask application and uses Jinja2 as its templating engine for the front-end.

## [4] Bastion Box
- This EC2 instance specifically handles the connection into the private subnet to provide extra security for the Postgres database.

## [5] Postgres Server Database
- The database will be hosted on a t2.micro EC2 instance using a Ubuntu 20.04 server with 8GB of storage. It will hold both user information and definitions.

## [6] Third-Party API
- The app int he EX2 will make a call to the external API at dictionaryapi.com if the definition is not found int he local database first. The return data is sent to the Internet Gateway [2], which will then be sent to the EC2 application that will template the UI for the User on the front-end.