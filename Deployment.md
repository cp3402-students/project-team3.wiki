## Overview

This document outlines our workflow and describes our infrastructure.

From the sample file:
> Describe your development and deployment workflow in enough detail that a new team member  or someone taking over the project could follow to successfully develop theme updates locally, then test and deploy them to your staging and live sites. This should include aspects such as project management, version control, testing and automation. HIDE PASSWORDS / APIs / ETC.


## Local Development Environment & Git Setup
> If a team member does not have their own local development environment the below outlines setting up a local development environment using Docker.

### Docker Install
- Install [Docker](https://docs.docker.com/get-docker/)
	- Make sure Hyper-V is enabled in Windows.
		- Right click on the Windows button & select "Apps and Features"
		- Select **Program and Features** under related settings
		- Select **Turn Windows Features on or off**
		- Select **Hyper-V** and click **OK**
- Create a Docker Compose config
	- Create a folder for the project
	- In the directory for the project create "docker-compose.yaml"
	- Add 
	    ```yaml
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
- Navigate to ```wordpress/wp-content/themes/ ```
- Run the below git command to create a folder called u3a-theme that contains the repo
	```
  git clone https://github.com/cp3402-students/project-team3 u3a-theme 
	```
- Add your name to the "Team Members" section in the README.md
- Commit your change using 
	```
	git commit -m "Add my-name to team members"
	```
- Push the changes back to the remote 
	```
	git push
	```
- Check the project repo on GitHub to make sure Git is working correctly 

## Workflow
> Section detailing the general workflow process used in the development and deployment of u3a-theme.

### Initialising 
The general workflow for adding features to u3a-theme is as follows:
- Clone the repo
	- The repository is designed to be placed inside ```wordpress/wp-content/themes/u3a-theme``` in your local development environment. No LDE? [See above](https://github.com/cp3402-students/project-team3/wiki/Deployment#local-development-environment--git-setup).
	- Run the below git command from inside `/themes/` to clone the repo to the correct folder.
		```
		git clone https://github.com/cp3402-students/project-team3 u3a-theme
		```

### Developing
- Before developing any features for the theme, first checkout the correct branch.
	- [Branch Details](https://github.com/cp3402-students/project-team3/wiki/Deployment#branches)
	- Run ```git fetch origin ``` to fetch all branches of the project
	- Run ```git checkout dev``` to switch to the developer branch
- While on the `dev` branch you can now freely make and commit changes
- When you are done committing changes you can push the changes back to the remote so the team can continue working on that feature.
### Testing on the staging server
- When the `dev` branch is ready for testing it is merged with  the `stage` branch
	 ```
	git checkout stage
	git merge dev
	git push
	```
- When the staging branch is updated a GitHub runner on the repo pushes these changes to the remote on the staging server so the theme can be seen in a semi-live environment for testing.

### Deploying the theme to the live server
- When testing is complete, make a pull request to the main branch for deployment.
- Assign another member of the team as the reviewer of the pull request.
	- This member then reviews the changes to make sure no in-development code has made it through the staging server tests
	- This member then merges the pull request to main.
- This will then activate a separate GitHub runner which pushes the content of the `main` branch to the live server.

### Documentation
#### Documentation Summary
- Documentation is updated **as the theme develops**. Any change to the website, theme or deployment tools should be documented as soon as it occurs in the following files.
- [Site.md](Site) : This is all documentation for the maintainer of the website. 
	- For example, adding content to the website should be included here and specify if certain content should be posts or pages, what categories or tags, what plug-in integrations, etc.
- [Theme.md](Theme) : This is all documentation relevant to developing the U3A theme.
	- For example, any styling decisions such as colours should be included here. 
	- Also, include information for any files that are custom or edited for this theme.
- [Deployment.md](Deployment) : The current document. This should contain any information for creating, testing or deploying the theme.
	- For example, if the server addresses change they should be updated in here.

#### Creating & Editing Documentation
- The documentation for the U3A theme is hosted on the Wiki.
- To clone the Wiki repo into the current directory run the below command
	```
	git clone https://github.com/cp3402-students/project-team3.wiki.git
	```
- For any information about linking throughout the Wiki or including assets SEE: [GitHub Markdown Documentation](https://docs.github.com/en/get-started/writing-on-github)

### Adding client content for testing
- This should be done on the staging server and then exported and brought into your local development environment if necessary.
- This way the content is all in one place and can easily be migrated to the production server when it is ready.
- For more detailed information SEE: [Site Maintainer Documentation](Site)

### Keeping up to date
- The team runs weekly meetings (stand-up) at the conclusion of a sprint (week)
- The project is tracked in Trello - see Discord #resources-and-links for link to Trello board.
	- The expectation is that next actions is a list of things that you will achieve in the next sprint (week)
	- Trello also contains team expectation documentation
- Discord is the primary communication method
	- Integrated are:
		- GitHub
			- #git-trello-updates displays any commits, merges, etc on any branch once it pushed back to the GitHub.
		- Trello via Zapier
			- #git-trello-updates posts a message anytime a card is placed into the "Done" list. 
- Make sure to update documentation in [Theme](Theme) as the theme is developed.
### Branch Overview

```mermaid
%%{init: { 'logLevel': 'debug', 
'theme': 'base' } }%%
gitGraph
	commit
    branch stage
    branch dev
    checkout stage
    checkout dev
    commit
    commit
    commit
    commit
    checkout stage
    merge dev tag:"test dev on staging server"
    checkout main
    merge stage tag:"pull request to main for deployment to production server"
    checkout dev
    commit
    commit
    commit
```

## Git Reference Sheet
>Git command reference sheet with theme branch information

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

## Branches
> Section detailing the branches in use for the development and deployment of u3a-theme.

Name    | Description
--------|------------
`main`  | The master branch that's automatically deployed to the production server - Only tested and working code should go here
`stage` | This branch is for testing code. Commits to this branch are automatically deployed to the staging server. Feel free to break stuff here!
`dev`   | Our main development branch. Work-in-progress code should go here, and it's the branch we use more frequently.

## Web servers
> We have 2 web servers hosted on DigitalOcean. This section outlines the details of each server.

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

### GitHub Runners

We currently have 2 active GitHub Runners, which are installed on the `jcu-web-stage` and `jcu-web-prod` servers.

#### Restarting the Runners
The runners can sometimes fail to build and push. If this occurs the following steps should allow you to fix the issue and force the GitHub Action to work.

1. SSH into the appropriate server
	- SEE: [Web Servers](https://github.com/cp3402-students/project-team3/wiki/Deployment#web-servers) & [Branches](https://github.com/cp3402-students/project-team3/wiki/Deployment#branches) for details.
2. Run the below command on the server to navigate to where the actions runner is located
	```
	cd /opt/github/runner/actions-runner
	```
3. Run the below command to restart the GitHub runner
	```
	./svc .sh start
	```
4. Manually trigger the jobs that failed from inside [GitHub Actions](https://github.com/cp3402-students/project-team3/actions)

## Security
My password is `hunter2`. /s
