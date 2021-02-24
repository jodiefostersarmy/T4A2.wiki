<p align="center">
<img src="https://github.com/jodiefostersarmy/T4A2/blob/main/docs/images/dictionary.jpg" width="30%" height="auto" />
</p>


# T4A2 Description

T4A2 is a project created for the last assessment at Australian Institute of Technology's Code, Cloud and Cyber bootcamp course. It is an application that allows the user to look up words via a dictionary API and stores them in a private database. After a set amount of time, the app will send a notification to the user's account or device to remind them in hopes of improving their vocabulary. The aim is to expose the user to an evidence-based learning technique called 'Spaced Repetition', that was traditionally performed with flash cards.

## Purpose

The purpose of this app is to solve the problem of [lethologica](https://www.bbc.com/future/article/20160202-lethologica-when-a-words-on-the-tip-of-your-tongue#:~:text=Lethologica%20is%20the%20technical%20term,word%20derived%20from%20classical%20Greek.); another way of saying this is where we have a word 'on the tip of our tongue'. 

By categorising definitions, we create associations between ideas like similarities/differences, to simplify our understanding of the world. Along with regular exposure to the words and their definitions, we commit them to long-term memory as repetition elicits strong chemical interactions at the synapse of our neuron. 

This will mean a more effective and efficient work flow for those who need to perform on a high level in their communication, ranging from students all the way to professionals working in a wide range of industries.


## Functionality/Features

- Authenticate users on login.
- Allow users to save words to personal database.
- Notifications for timestamped definitions
    - Web interface notifications
    - Email/SMS forwarding (Twilio)
- CRUD functionality
    - Folder description
    - Folder images CRUD
    - Update email address
    - Save words
    - Delete words
- Tagging functionality
    - Attach tag to words to categorise into folders
    - e.g. such as 'philosophical terms', 'social science', 'scientific', or even based on 'project'

## Target Audience

- Students // From kindergarten to tertiary students
- Professionals // Any professional who requires a high level of communication in their job
- Retirees // Who would like to train their explicit long-term memory
- Hobbyists // People who like crosswords or reading leisurely

## Tech Stack

- Python / Language used for the backend
- PostgreSQL / Used as the Relational Database Management System for user information and definition database
- Markdown / Used for the README and other documentation
- Flask / Web framework for the application
- Jinja2 / Web templating to connect the Python backend with the front-end.
- Gunicorn / WSGI server to forward the HTTP requests to our app end points.
- HTML5 / Web page template language
- NGINX / Web server for our application
- Amazon EC2 / Cloud computer which holds our application and database
- Amazon VPC / Virtual Private Cloud that secures our EC2 app to the Postgres database in a private subnet in the VPC.
- Docker / Contains the images of our flask application that will run on EC2 instances