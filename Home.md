# T4A2 Description

T4A2 is a project borne from the requirement of the last assessment at Australian Institute of Technology's Code, Cloud and Cyber bootcamp course. It is an application that allows the user to look up words via a dictionary API and stores them in a private database. After a set amount of time, the app will text the word to the user's mobile to remind them in hopes of improving their vocabulary. The aim is to expose the user to an evidence-based learning technique called 'Spaced Repetition', that was traditionally performed with flash cards.

## Purpose

T4A2 is a dictionary app that searches a third-party dictionary API for the definition of a chosen word and stores the word and its definition in the user's profile local database and the applications database. Its job is to build a personal dictionary for that particular user, and the app will send a reminder of this definition either by email or SMS after a certain amount of time has elapsed.

The app will search the local app database first to see if that word has been stored by another user, but if it hasn't, it will call the third-party dictionary API and return the definition, and also save this word to the app's definition database. The aim is to prevent calling the API unnecessarily and incurring large costs, instead it will search the local definition database.

Essentially this app is a learning tool that builds off of the spaced repetition method, and it solves the problem of having to look up a word multiple times, the app aims to assist the user's desire to commit each word to their long-term memory.

## Functionality/Features

- Can search local database/third-party API for dictionary definitions
- Email/SMS forwarding (Twilio)
- User dashboard
    - Goal visualiser that keeps the user's goals in focus
    - A tracker that allows the user to define goals of words to learn per week/month/year
- CRUD functionality
    - Folder description
    - Folder images CRUD
    - Update email address
    - Saved words
- Web interface notifications
- Personal definition database counter
- Allows words to be put into folder/s nominated by user
    - e.g. such as 'philosophical terms', 'social science', 'scientific', or even based on 'project'

## Target Audience

- Students of all levels, as it acts like digital flash cards/learning tool
- Authors/Journalists who want to use correct wording to create the desired effect
- Retirees who would like to maintain an active mind
- Cross word enthusiasts
- ...Or just your general erudite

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