## Project structure

```text
flask_login_registration/
├── app.py
├── schema.sql
├── requirements.txt
├── .env.example
├── README.md
├── templates/
│   ├── base.html
│   ├── login.html
│   ├── register.html
│   ├── dashboard.html
│   └── 404.html
└── static/
    └── style.css

```

# Flask Login -- Docker and Jenkins Deployment Guide

This guide explains how to clone the Flask Login project from GitHub,
configure it, run it locally with Docker Compose, publish its Docker
image to Docker Hub, and automate the build and push process with
Jenkins.

> **Scope:** This guide covers Git, Python (optional local testing),
> Docker, Docker Compose, Docker Hub, and Jenkins only. Kubernetes is
> intentionally excluded.

------------------------------------------------------------------------

## 1. Project overview

The project contains a Flask application with a MySQL database.

-   **Application:** Flask / Python
-   **Database:** MySQL 8.4
-   **Containerization:** Docker
-   **Local multi-container setup:** Docker Compose
-   **CI/CD:** Jenkins
-   **Image registry:** Docker Hub

The Docker image used in this project is:

``` text
intekhab5442/flask-login-app
```

The application container connects to the MySQL Compose service using
the hostname `db` on port `3306`. Docker Compose provides service-name
DNS between containers, so `localhost` should not be used as the
database host from inside the Flask container.

## 2. Prerequisites

Install or prepare the following:

1.  A GitHub account with access to the project repository.
2.  Git.
3.  Docker Engine.
4.  Docker Compose v2 (`docker compose` command).
5.  A Docker Hub account.
6.  A Jenkins server with access to the project repository.
7.  A Jenkins agent that has Docker CLI installed and permission to
    communicate with the Docker daemon.

On Ubuntu, verify the tools:

``` bash
git --version
docker --version
docker compose version
```

Expected output: each command prints an installed version. If a command
is not found, install that tool before continuing.

Check that Docker is running:

``` bash
sudo systemctl status docker --no-pager
```

Expected: `active (running)`.

> **Security:** Do not put passwords, access tokens, or other secrets in
> Git, a Dockerfile, a Jenkinsfile, or screenshots shared publicly.

## 3. Clone the project from GitHub

Open the project repository on GitHub and copy its HTTPS clone URL.

``` bash
git clone https://github.com/<GITHUB_USERNAME>/<REPOSITORY_NAME>.git
cd <REPOSITORY_NAME>
```

Replace the placeholders with the actual GitHub username and repository
name.

Check that the expected project files are present:

``` bash
ls -la
```

The project should include files such as:

``` text
app.py
Dockerfile
docker-compose.yml
requirements.txt
schema.sql
.env.example
.gitignore
.dockerignore
README.md
```

The exact list may vary if the project is updated.

Check the current Git branch and working tree:

``` bash
git branch --show-current
git status
```

Expected: the intended branch is shown and the working tree is clean.

## 4. Configure environment variables

The application and database use environment variables for
configuration.

Create a local `.env` file from the example:

``` bash
cp .env.example .env
```

Open `.env` in a text editor and fill in the values required by the
project's `.env.example` and `docker-compose.yml`.

Typical database settings used by the Flask application include:

``` dotenv
DB_HOST=db
DB_PORT=3306
DB_USER=<database_user>
DB_PASSWORD=<strong_database_password>
DB_NAME=flask_auth
```

The MySQL container may also require `MYSQL_ROOT_PASSWORD` and
`MYSQL_DATABASE`, depending on the current Compose file. Use the
variable names already defined in `.env.example` and
`docker-compose.yml`; do not invent new names or remove required
settings.

Important configuration points:

-   For the Flask container, the database host must be the Compose
    service name `db`, not `localhost`.
-   The database port inside the Compose network is `3306`.
-   Use a strong password.
-   Keep `.env` private. It must not be committed to Git or included in
    the Docker image.

Confirm that `.env` is ignored by Git:

``` bash
git check-ignore .env
```

Expected: `.env` is printed. If it is not, stop and correct `.gitignore`
before committing or pushing changes.

The project's `.dockerignore` should also exclude sensitive and
unnecessary files. At minimum, check that it contains:

``` text
.env
.git
.gitignore
env/
venv/
__pycache__/
*.pyc
.pytest_cache/
```

## 5. (Optional) Run the application locally without Docker

This step is optional. It is useful when making Python changes and
debugging the application before containerizing it.

Create and activate a virtual environment:

``` bash
python3 -m venv venv
source venv/bin/activate
```

Install dependencies:

``` bash
pip install -r requirements.txt
```

A local Python run requires a reachable MySQL database and suitable
environment variables. The Compose configuration uses `DB_HOST=db`,
which is correct inside Docker Compose but normally will not resolve
from the host. If testing directly on the host, configure the database
host and port for the host environment without changing the container
configuration.

Start the Flask application using the project's documented run command.
For this project, the Dockerfile starts it with:

``` bash
python app.py
```

Open `http://127.0.0.1:5000` in a browser if the application starts
successfully.

When finished:

``` bash
deactivate
```

## 6. Build and run with Docker Compose

From the project directory, build the application image and start the
application and database:

``` bash
docker compose up -d --build
```

Check the running containers:

``` bash
docker compose ps
```

Expected:

-   The Flask web service is running.
-   The MySQL service is running and should become healthy according to
    its health check.

If a service is still starting, inspect its logs:

``` bash
docker compose logs --tail=100
```

Or inspect one service at a time:

``` bash
docker compose logs --tail=100 web
docker compose logs --tail=100 db
```

Open the application at:

``` text
http://localhost:5000
```

Use the application's login and registration pages to verify that the
web interface loads and that database-backed functionality works.

### Database initialization note

The Compose setup mounts `schema.sql` into MySQL's initialization
directory. MySQL runs initialization scripts when the database data
directory is first initialized.

If a named MySQL volume already contains a database, changing
`schema.sql` does not automatically rerun the initialization script.
Make database schema changes deliberately and back up important data
before applying them.

### Stop the Compose application

Stop and remove the containers and Compose network while keeping the
named database volume:

``` bash
docker compose down
```

> Do not use `docker compose down -v` when you want to preserve the
> MySQL database. The `-v` option removes Compose-managed volumes and
> can delete database data.

## 7. Build the Docker image

The project's Dockerfile uses Python 3.12 slim, installs the packages
from `requirements.txt`, copies the application into `/app`, exposes
port `5000`, and starts `app.py`.

Build the image:

``` bash
docker build -t <DockerHub USERNAME>/flask-login-app:1.0 .
```

Check that it exists:

``` bash
docker image ls <DockerHub USERNAME>/flask-login-app
```

Expected: the `1.0` tag appears in the image list.

Before building, check that `.dockerignore` exists and excludes `.env`,
`.git`, virtual environments, Python cache files, and test cache files.
This keeps secrets and unnecessary files out of the build context.

## 8. Log in to Docker Hub and push the image

Log in interactively:

``` bash
docker login
```

Enter the Docker Hub username and password or access token when
prompted. Prefer a Docker Hub access token for automation.

Push the image:

``` bash
docker push <DockerHub USERNAME>/flask-login-app:1.0
```

Expected: Docker uploads the image layers and finishes with a successful
push message.

Verify that the image can be pulled:

``` bash
docker pull <DockerHub USERNAME>/flask-login-app:1.0
docker image inspect <DockerHub USERNAME>/flask-login-app:1.0 --format '{{.RepoTags}}'
```

Expected:

``` text
[intekhab5442/flask-login-app:1.0]
```

You can also open the Docker Hub repository and confirm that the `1.0`
tag is listed.

### Image versioning rule

Do not overwrite a release tag for every change. Increment the version
for each new image, for example:

-   `1.0` -- first published image
-   `1.1` -- next application update
-   `1.2` -- later update

Use the same new tag consistently in the build, push, and deployment
configuration.

## 9. Prepare Jenkins

Jenkins must be able to:

-   Reach the GitHub repository.
-   Check out the source code.
-   Run Docker commands.
-   Authenticate to Docker Hub securely.
-   Build and push the image.

### 9.1 Confirm Docker access for Jenkins

On the Jenkins machine or the Jenkins agent that will run the pipeline,
check:

``` bash
docker --version
docker info
```

The Jenkins build agent must be able to use the Docker daemon without
interactive `sudo` prompts.

On a Linux host where Jenkins runs as the `jenkins` user, an
administrator can grant Docker group access if that is the chosen setup:

``` bash
sudo usermod -aG docker jenkins
```

Restart Jenkins so the service picks up the updated group membership:

``` bash
sudo systemctl restart jenkins
```

Then verify the Jenkins user's Docker access using the host's normal
administrative method. Group membership in the `docker` group is
effectively root-level access on that machine. Grant it only to trusted
Jenkins agents and administrators.

If Jenkins uses a separate agent, configure Docker access on that agent
instead of assuming the controller's Docker installation is available to
it.

### 9.2 Add Docker Hub credentials in Jenkins

1.  Open the Jenkins dashboard.
2.  Go to **Manage Jenkins → Credentials**.
3.  Select the appropriate credentials store and domain (commonly
    **Global**).
4.  Choose **Add Credentials**.
5.  Set **Kind** to **Username with password**.
6.  Enter your Docker Hub username.
7.  Use a Docker Hub access token as the password.
8.  Set the ID to:

``` text
dockerhub-credentials
```

9.  Save the credential.

The Jenkinsfile below refers to this exact credential ID. If you choose
a different ID, update the Jenkinsfile to match.

Do not write the Docker Hub token directly in the Jenkinsfile.

## 10. Create a Jenkins Pipeline job

1.  Open the Jenkins dashboard.
2.  Select **New Item**.
3.  Enter a job name, for example `flask-login-pipeline`.
4.  Select **Pipeline** and click **OK**.
5.  In the job configuration, find the **Pipeline** section.
6.  Set **Definition** to **Pipeline script from SCM**.
7.  Set **SCM** to **Git**.
8.  Enter the GitHub repository URL.
9.  If the repository is private, select the Jenkins GitHub credential
    that has read access to it. Do not use the Docker Hub credential for
    GitHub.
10. Set the branch specifier to the correct branch, for example
    `*/main`.
11. Set **Script Path** to `Jenkinsfile`.
12. Save the job.

For automatic builds after GitHub changes, configure a GitHub webhook to
the Jenkins endpoint and enable the corresponding GitHub trigger in
Jenkins. This requires Jenkins to be reachable by GitHub and the webhook
to be configured securely. If webhook connectivity is not available, run
the job manually or configure polling.

## 11. Run and verify the Jenkins pipeline

1.  Open the `flask-login-pipeline` job.
2.  Select **Build Now**.
3.  Open the new build number.
4.  Select **Console Output**.
5.  Watch the stages complete.

Expected stages:

1.  Checkout
2.  Build Docker Image
3.  Login and Push to Docker Hub

A successful build should end with a message similar to:

``` text
Pipeline completed: Docker image was built and pushed.
Finished: SUCCESS
```

The exact build number and image tag depend on the Jenkins run.

Open Docker Hub and verify that a new tag exists under:

``` text
intekhab5442/flask-login-app
```

You can also verify from a machine with Docker access:

``` bash
docker pull intekhab5442/flask-login-app:<IMAGE_TAG>
```

Replace `<IMAGE_TAG>` with the tag printed in the Jenkins console.

## 12. Normal development workflow

For each application update:

1.  Make the code change.
2.  Test the application locally where practical.
3.  Check that `.env` and other secrets are not staged.
4.  Commit and push the change to the GitHub branch configured in
    Jenkins.
5.  Run the Jenkins job (or let the webhook trigger it).
6.  Confirm that the pipeline finishes successfully.
7.  Verify the new image tag in Docker Hub.

Useful Git checks:

``` bash
git status
git diff
git diff --cached
```

Useful Docker checks:

``` bash
docker image ls
docker compose ps
docker compose logs --tail=100
```

## 13. Precautions and good practices

-   **Protect secrets:** Never commit `.env`, database passwords, Docker
    Hub tokens, or private keys.
-   **Use `.gitignore` and `.dockerignore`:** They serve different
    purposes. `.gitignore` prevents files from being committed;
    `.dockerignore` prevents files from entering the Docker build
    context.
-   **Use Jenkins Credentials:** Store registry credentials in Jenkins
    and reference them by credential ID.
-   **Use versioned image tags:** Avoid relying only on `latest`; retain
    a traceable tag for each build.
-   **Protect the Docker daemon:** Membership in the Docker group grants
    powerful host-level access.
-   **Use a private repository when needed:** A public GitHub repository
    should not contain secrets or private data.
-   **Back up database data:** A named Docker volume persists data
    across ordinary container replacement, but it is not a backup.
    Maintain separate backups for important data.
-   **Be careful with volume removal:** `docker compose down -v` can
    delete the database volume.
-   **Check initialization behavior:** MySQL initialization scripts
    generally run only when the data directory is first created.
-   **Use production-grade serving for production:** The Dockerfile
    currently starts the application with `python app.py`. Review the
    Flask server configuration and use a production WSGI server and
    suitable deployment settings before exposing the application to real
    users.
-   **Review pipeline permissions:** Limit who can edit Jenkinsfiles,
    credentials, and jobs that can access the Docker daemon.

## 14. Basic troubleshooting

Use these checks only when the corresponding step fails.

  -----------------------------------------------------------------------
  Symptom                             What to check
  ----------------------------------- -----------------------------------
  `docker: command not found`         Install Docker CLI on the machine
                                      or Jenkins agent running the
                                      command.

  Docker daemon permission denied     Check that Docker is running and
                                      that the executing user has
                                      permission to access it.

  Flask cannot connect to MySQL       Check that both Compose services
                                      are running, the database is
                                      healthy, and the Flask container
                                      uses `DB_HOST=db`.

  MySQL initialization did not run    Check whether the named MySQL
                                      volume already existed.
                                      Initialization scripts do not
                                      automatically rerun against an
                                      existing data directory.

  Port 5000 is already in use         Check which host process or
                                      container is using the port and
                                      choose an available host port if
                                      necessary.

  Docker Hub push is denied           Verify the image name, Docker Hub
                                      permissions, and login credentials.

  Jenkins cannot find `Jenkinsfile`   Check the repository root,
                                      configured branch, and Script Path.

  Jenkins cannot run Docker           Check Docker access on the actual
                                      Jenkins agent executing the stage.

  Jenkins cannot clone a private      Configure a GitHub credential with
  repository                          repository read access in the job's
                                      SCM settings.
  -----------------------------------------------------------------------

Avoid destructive cleanup commands as a first response to a problem. In
particular, do not remove Docker volumes or delete database data to
troubleshoot an application or pipeline failure.

------------------------------------------------------------------------

## 15. Project completion checklist

-   [ ] Project cloned from GitHub.
-   [ ] `.env` created locally and kept out of Git.
-   [ ] `.dockerignore` and `.gitignore` checked.
-   [ ] Flask and MySQL started with Docker Compose.
-   [ ] Application tested at `http://localhost:5000`.
-   [ ] Docker image built with a versioned tag.
-   [ ] Image pushed and verified on Docker Hub.
-   [ ] Jenkins can access the GitHub repository.
-   [ ] Docker Hub token stored in Jenkins Credentials.
-   [ ] `Jenkinsfile` committed to the repository.
-   [ ] Jenkins Pipeline job configured from SCM.
-   [ ] Jenkins pipeline completed successfully.
-   [ ] New image tag verified on Docker Hub.

**End of guide.**


