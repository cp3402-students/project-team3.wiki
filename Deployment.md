## Overview

This document outlines our workflow and describes our infrastructure.

From the sample file:
```
Describe your development and deployment workflow in enough detail that a new team member
or someone taking over the project could follow to successfully develop theme updates
locally, then test and deploy them to your staging and live sites. This should include
aspects such as project management, version control, testing and automation.
HIDE PASSWORDS / APIs / ETC.
```

## Local Development Environment & Git Setup
> If a team member does not have their own local development environment the below outlines setting up a local development environment using Docker.

### Docker Install
- Install [Docker](https://docs.docker.com/get-docker/)
	- Make sure Hyper-V is enabled in Windows.
- Create a Docker Compose config
	- Create a folder for the project
	- In the directory for the project create "docker-compose.yaml"
	- Add 
		```
		version: "3.6"
		services:
		 wordpress:
		   image: wordpress:latest
		   container_name: wordpress
		   volumes:
			 - ./wordpress:/var/www/html
		   environment:
			 - WORDPRESS_DB_NAME=wordpress
			 - WORDPRESS_TABLE_PREFIX=wp_
			 - WORDPRESS_DB_HOST=db
			 - WORDPRESS_DB_USER=root
			 - WORDPRESS_DB_PASSWORD=password
		   depends_on:
			 - db
			 - phpmyadmin
		   restart: always
		   ports:
			 - 8080:80
		 
		 db:
		   image: mariadb:latest
		   container_name: db
		   volumes:
			 - db_data:/var/lib/mysql
		   environment:
			 - MYSQL_ROOT_PASSWORD=password
			 - MYSQL_USER=root
			 - MYSQL_PASSWORD=password
			 - MYSQL_DATABASE=wordpress
		   restart: always
		 
		 phpmyadmin:
		   depends_on:
			 - db
		   image: phpmyadmin/phpmyadmin:latest
		   container_name: phpmyadmin
		   restart: always
		   ports:
			 - 8180:80
		   environment:
			 PMA_HOST: db
			 MYSQL_ROOT_PASSWORD: password
		 
		volumes:
		 db_data:
		```
	- Change the given user credentials in the docker-compose file.
- Navigate to project directory and run the below command to create the Docker containers by downloading the images from the Docker Hub.
	```
		docker-compose up
	```
 -  Open a browser and navigate to localhost:8080 (default) and follow the prompts to finalize the WordPress installation.
 - In the future use either Docker commands or the Docker Desktop application to start/stop the Docker environment.

### Clone Project Repo
- Inside your project directory you should now have a directory called 'wordpress'
- Navigate to wordpress/wp-content/themes/
- Run ```git clone https://github.com/cp3402-students/project-team3 u3a-theme ```
    - This should create a folder called u3a-theme that contains the repo
- Add your name to the "Team Members" section in the README.md
- Commit your change (```git commit -m "Add my-name to team members"```)
- Push the changes back to the remote (```git push```)
- Check the project repo on GitHub to make sure Git is working correctly 

## Workflow
> Section detailing the general workflow process used in the development and deployment of u3a-theme.

TODO: More details
* clone repo
* checkout dev branch
* make changes
* commit changes
* merge dev branch to stage branch for testing
* make pull request to main branch for deployment
* merge pull request to main branch

## Security
My password is `hunter2`.

## Git Skinny
>Git command reference sheet

Cloning the repo:
```sh
git clone git@github.com:cp3402-students/project-team3.git
```

Staging files for commit:
```sh
git add somefile.php
```

Making a commit:
```sh
git commit -m "Describe changes you've made here"
```

Pushing a commit to the repo:
```sh
git push
```

Pulling changes from the repo:
```sh
git pull
```

Changing branch:
```sh
git checkout branchname
```

### Branches
> Section detailing the branches in use for the development and deployment of u3a-theme.

Name    | Description
--------|------------
`main`  | The master branch that's automatically deployed to the production server - Only tested and working code should go here
`stage` | This branch is for testing code. Commits to this branch are automatically deployed to the staging server. Feel free to break stuff here!
`dev`   | Our main development branch. Work-in-progress code should go here, and it's the branch we use more frequently.

## Web servers
We have 2 web servers hosted on DigitalOcean.

### Production server
| Field | Value         |
| ----- | ------------- |
| Name  | jcu-web-prod  |
| IP    | 170.64.204.10 |
| FQDN  | N/A           |
| OS    | Debian 12     |
| CPU   | 1vCPU         |
| RAM   | 500 MiB       |
| Disk  | 10 GiB        |

### Staging server
Field | Value
------|------------
Name  | jcu-web-stage
IP    | 170.64.194.84
FQDN  | N/A
OS    | Debian 12
CPU   | 1vCPU
RAM   | 500 MiB
Disk  | 10 GiB

## CI/CD

### Github Runners

We currently have 1 active Github Runner, which is installed on the `jcu-web-stage` server.