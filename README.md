<p align="center">
  <a href="" rel="noopener">
 <img width=200px height=200px src="https://i.imgur.com/6wj0hh6.jpg" alt="Project logo"></a>
</p>

<h3 align="center">Social-Network</h3>

<div align="center">

[![Status](https://img.shields.io/badge/status-active-success.svg)]()
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](/LICENSE)

</div>

---

## 📝 Table of Contents

- [About](#about)
- [Features](#features)
- [Technologies Used](#technologiesused)
- [Getting Started](#getting_started)
- [Deployment](#deployment)
- [Usage](#usage)
- [Built Using](#built_using)
- [Contributing](../CONTRIBUTING.md)
- [Authors](#authors)

## 🧐 About <a name = "about"></a>

This project is a Facebook-like social network application that includes features such as followers, profiles, posts, groups, notifications, and chats. The application is built using a JavaScript framework for the frontend and a Go backend with SQLite as the database.

## 🧐 Features <a name = "features"></a>

The application includes the following features:

User registration and login with sessions and cookies for authentication
User profiles with public and private settings
Ability to follow/unfollow other users
Creation of posts and comments with privacy settings
Creation of groups with invitations and requests
Real-time private and group messaging using Websocket
Notifications for following requests, group invitations and requests, and group events using Websocket
Dockerized deployment with separate backend and frontend images

## 🧐 Technologies Used <a name = "technologiesused"></a>

Frontend: React (JavaScript framework)
Backend: Golang (Go programming language)
Database: SQLite
WebSocket: Gorilla WebSocket package
Migration: golang-migrate package
Authentication: Sessions and cookies
Containerization: Docker

## 🏁 Getting Started <a name = "getting_started"></a>

Clone the repository
Set up the frontend and backend environments
Install dependencies for both frontend and backend
Configure the database and migrations
Start the frontend and backend servers

### Installing

A step by step series of examples that tell you how to get a development env running.

Say what the step will be

```
Give the example
```

And repeat

```
until finished
```

End with an example of getting some data out of the system or using it for a little demo.

## 🔧 Running the tests <a name = "tests"></a>

Explain how to run the automated tests for this system.

### Break down into end to end tests

Explain what these tests test and why

```
Give an example
```

### And coding style tests

Explain what these tests test and why

```
Give an example
```

## 🎈 Usage <a name="usage"></a>

Once the application is running, users can access the following features:

Registration and login
Follow/unfollow other users
View profiles (public or private)
Create and interact with posts (text, images, GIFs)
Create and join groups
Participate in group events
Send private messages and group messages
Receive notifications for various activities

## 🚀 Deployment <a name = "deployment"></a>

The application is designed to be containerized using Docker. There are separate Docker images for the frontend and backend components. Follow these steps to deploy the application:

Build the Docker images for frontend and backend
Run the Docker containers
Ensure the frontend and backend containers are communicating properly

## ⛏️ Built Using <a name = "built_using"></a>

- [SQlite](https://www.SQlite.com/) - Database
- [Golang](https://golang.com/) - Server Framework
- [VueJs](https://vuejs.org/) - Web Framework
- [NodeJs](https://nodejs.org/en/) - Server Environment
- [Packages] - gorilla/websocket, golang-migrate, sql-migration, migration, sqlite3, bcrypt, UUID

## ✍️ Authors <a name = "authors"></a>

- [@Cisall](https://github.com/Cheibany) - Idea & Initial work
- [@Mouwade](https://github.com/mouwade) - Idea & Initial work
- [@itine](https://github.com/itine) - Idea & Initial work
- [@aadieng](https://github.com/aadieng) - Idea & Initial work
- [@aniasse](https://github.com/aniasse) - Idea & Initial work
