Welcome to the project-team3 wiki!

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