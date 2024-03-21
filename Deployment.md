Deployment
==========

This document outlines our workflow and describes our infrastructure.

From the sample file:
```
Describe your development and deployment workflow in enough detail that a new team member or someone taking over
the project could follow to successfully develop theme updates locally, then test and deploy them to your staging
and live sites. This should include aspects such as project management, version control, testing and automation.
HIDE PASSWORDS / APIs / ETC.
```

Workflow
--------
TODO: More details
* clone repo
* checkout dev branch
* make changes
* commit changes
* merge dev branch to stage branch for testing
* make pull request to main branch for deployment
* merge pull request to main branch

Security
--------
My password is `hunter2`.

Git Skinny
----------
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
Name    | Description
--------|------------
`main`  | The master branch that's automatically deployed to the production server - Only tested and working code should go here
`stage` | This branch is for testing code. Commits to this branch are automatically deployed to the staging server. Feel free to break stuff here!
`dev`   | Our main development branch. Work-in-progress code should go here, and it's the branch we use more frequently.

Web servers
-----------
We have 2 web servers hosted on DigitalOcean.

### Production server
Field | Value
------|------------
Name  | jcu-web-prod
IP    | 170.64.204.10
FQDN  | N/A
OS    | Debian 12
CPU   | 1vCPU
RAM   | 500 MiB
Disk  | 10 GiB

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

CI/CD
-----

### Github Runners

We currently have 1 active Github Runner, which is installed on the `jcu-web-stage` server.