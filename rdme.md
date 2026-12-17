


## Experiment 1 --- Git repository, branching and merging

### Configure Git (one-time setup)

``` bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
git config --global --list
```

### Initialize and inspect a repository

``` bash
mkdir project-name
cd project-name
git init
git branch -M main
git status
```

### Stage, commit and inspect changes

``` bash
git status
git add filename
git add .
git commit -m "Meaningful commit message"
git log --oneline
git log --oneline --graph --all
git diff
git diff --staged
```

### Feature branch workflow

``` bash
git switch main
git pull origin main
git switch -c feature/login
# Make changes
git add .
git commit -m "Add login feature"
git push -u origin feature/login
```

After the Pull Request is merged:

``` bash
git switch main
git pull origin main
git branch -d feature/login
```

### Branch and merge commands

``` bash
git branch
git branch -a
git switch branch-name
git switch -c new-branch
git merge feature/login
git merge --abort
```

### Resolve a merge conflict

``` bash
git status
# Edit the conflicted file and remove conflict markers
git add conflicted-file
git commit
```

### Undo and recovery

``` bash
git restore filename
git restore --staged filename
git stash
git stash list
git stash pop
git revert COMMIT_ID
git reset --soft HEAD~1
```

`git revert` is generally safer for undoing commits already shared with
others. Use `git reset` carefully.

### Remote repository commands

``` bash
git remote -v
git remote add origin https://github.com/USERNAME/REPOSITORY.git
git remote set-url origin https://github.com/USERNAME/REPOSITORY.git
git fetch
git pull
git push -u origin main
git push
```

------------------------------------------------------------------------

## Experiment 2 --- GitHub CLI and VS Code

### Verify tools

``` bash
git --version
gh --version
code --version
```

### Authenticate GitHub CLI

``` bash
gh auth login
gh auth status
```

### Create, clone and view repositories

``` bash
gh repo create REPOSITORY --public
gh repo create REPOSITORY --public --source=. --remote=origin --push
gh repo clone USERNAME/REPOSITORY
gh repo view
gh repo view --web
```

### Pull Request commands

``` bash
gh pr create
gh pr list
gh pr view
gh pr view --web
gh pr checkout PR_NUMBER
gh pr checks
gh pr merge
```

### GitHub Actions commands

``` bash
gh workflow list
gh run list
gh run view
gh run watch
gh run view --log
gh run rerun RUN_ID
```

### Open VS Code from terminal

``` bash
code .
code filename
```

Useful extensions: Python, Docker, YAML and GitHub Actions. Use the
Source Control panel to stage, commit and push changes.

------------------------------------------------------------------------

## Experiment 3 --- GitHub Actions: Python linting and testing

### Create project and virtual environment

``` bash
mkdir python-ci-demo
cd python-ci-demo
python3 -m venv .venv
source .venv/bin/activate
```

### Install dependencies

``` bash
python -m pip install --upgrade pip
pip install pytest ruff
pip freeze
```

If a `requirements.txt` exists:

``` bash
pip install -r requirements.txt
```

### Run checks locally

``` bash
pytest -v
ruff check .
ruff check . --fix
deactivate
```

### Create workflow file

``` bash
mkdir -p .github/workflows
nano .github/workflows/python-ci.yml
```

The workflow should trigger on `push` to `main` and `pull_request`
targeting `main`; check out the repository, set up Python, install
`requirements.txt`, then run `ruff check .` and `pytest -v`.

### Commit and push

``` bash
git add .
git commit -m "Add Python lint and test workflow"
git push origin main
```

### Inspect runs

``` bash
gh workflow list
gh run list
gh run watch
gh run view --log
```

------------------------------------------------------------------------

## Experiment 4 --- Dockerfile and Flask application

### Create project

``` bash
mkdir flask-docker
cd flask-docker
nano app.py
nano requirements.txt
nano Dockerfile
```

Typical `requirements.txt`:

``` text
Flask
```

The Flask application must listen on `0.0.0.0` inside the container, for
example port `5000`.

### Optional: run Flask locally

``` bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python app.py
```

In another terminal:

``` bash
curl http://localhost:5000
```

### Build and run Docker image

``` bash
docker build -t flaskapp:v1 .
docker images
docker run -d --name flask-container -p 5000:5000 flaskapp:v1
```

### Test and inspect

``` bash
docker ps
docker ps -a
curl http://localhost:5000
docker logs flask-container
docker logs -f flask-container
docker inspect flask-container
```

### Stop and remove

``` bash
docker stop flask-container
docker start flask-container
docker rm -f flask-container
```

### Dockerfile directives

-   `FROM`: base image.
-   `WORKDIR`: working directory inside the image.
-   `COPY`: copy files into the image.
-   `RUN`: execute a build-time command.
-   `EXPOSE`: document the container port.
-   `CMD`: default command when the container starts.

------------------------------------------------------------------------

## Experiment 5 --- Docker image tagging and versioning

### Build versions

``` bash
docker build -t flaskapp:v1 .
# Change the application
docker build -t flaskapp:v2 .
```

### List and inspect images

``` bash
docker images
docker image ls
docker image inspect flaskapp:v1
```

### Run two versions on different host ports

``` bash
docker run -d --name flask-v1 -p 5001:5000 flaskapp:v1
docker run -d --name flask-v2 -p 5002:5000 flaskapp:v2
curl http://localhost:5001
curl http://localhost:5002
```

### Add another tag

``` bash
docker tag flaskapp:v2 flaskapp:latest
docker images
```

### Cleanup

``` bash
docker rm -f flask-v1 flask-v2
docker rmi flaskapp:v1 flaskapp:v2 flaskapp:latest
```

A tag is a label pointing to an image. Use unique version tags to
identify releases reliably.

------------------------------------------------------------------------

## Experiment 6 --- Docker Compose: Flask + PostgreSQL

### Create project files

``` bash
mkdir flask-postgres
cd flask-postgres
nano app.py
nano requirements.txt
nano Dockerfile
nano compose.yaml
nano .env
nano .gitignore
nano .dockerignore
```

Typical dependencies in `requirements.txt`:

``` text
Flask
psycopg2-binary
```

### Validate and start services

``` bash
docker compose config
docker compose up -d --build
```

### Check services

``` bash
docker compose ps
docker compose ps -a
```

Expected: `web` is running and `db` is healthy.

### Logs

``` bash
docker compose logs
docker compose logs web
docker compose logs db
docker compose logs -f
```

### Test Flask endpoints

``` bash
curl http://localhost:5000
curl -X POST http://localhost:5000/add \
  -H "Content-Type: application/json" \
  -d '{"name":"Student"}'
curl http://localhost:5000/students
```

### Open PostgreSQL shell

``` bash
docker compose exec db psql -U admin -d studentdb
```

Inside `psql`:

``` sql
\l
\dt
\d students
SELECT * FROM students;
\q
```

### Execute a shell inside a service

``` bash
docker compose exec web sh
docker compose exec db sh
```

### Stop and remove services

``` bash
docker compose stop
docker compose start
docker compose down
```

Remove the named volume and its database data:

``` bash
docker compose down -v
```

### Compose concepts to remember

-   `services`: application containers.
-   `build`: build from a Dockerfile.
-   `image`: use a prebuilt image.
-   `ports`: publish container ports on the host.
-   `environment`: pass variables into a container.
-   `.env`: values used for Compose variable interpolation.
-   `depends_on`: service startup dependency.
-   `healthcheck`: checks service readiness.
-   `volumes`: persist data.
-   Compose service DNS: Flask connects to PostgreSQL using hostname
    `db`, not `localhost`.

------------------------------------------------------------------------

## Experiment 7 --- GitHub Actions: Build Docker image on Push

### Go to project and inspect Git

``` bash
cd ~/Desktop/SDOA/flask-postgres
git status
```

### Create workflow

``` bash
mkdir -p .github/workflows
nano .github/workflows/build.yml
```

Configure the workflow with: - `on: push` for branch `main`. -
`actions/checkout` to check out source code. -
`docker/setup-buildx-action` to configure Buildx. -
`docker/build-push-action` to build the image. - `push: false` to build
on the GitHub runner without publishing to a registry.

### Check secret files are excluded

``` bash
cat .gitignore
cat .dockerignore
git status --short
```

Ensure `.env` is ignored and not tracked. If `.env` was previously
committed:

``` bash
git rm --cached .env
```

Commit that change. If a real secret was exposed, rotate it; removing it
from the latest commit does not erase it from Git history.

### Commit and push

``` bash
git add .
git commit -m "Add Docker build on push workflow"
git push origin main
```

Create a new GitHub repository using GitHub CLI:

``` bash
gh auth login
gh repo create flask-postgres --public --source=. --remote=origin --push
```

If the remote already exists:

``` bash
git remote -v
git push -u origin main
```

### Verify workflow

``` bash
gh workflow list
gh run list
gh run watch
gh run view --log
```

Or open the repository on GitHub and select **Actions**.

------------------------------------------------------------------------

## Troubleshooting quick reference

### Docker permission denied

``` bash
sudo docker ps
sudo docker compose ps
```

Optional Linux fix: add your user to the Docker group, then log out and
back in:

``` bash
sudo usermod -aG docker "$USER"
```

Docker-group membership grants root-equivalent privileges. Use only if
appropriate for your machine. `newgrp docker` can refresh group
membership in the current terminal.

### Container exits

``` bash
docker ps -a
docker logs CONTAINER_NAME
docker compose ps -a
docker compose logs SERVICE_NAME
```

### Port already in use

``` bash
sudo ss -ltnp
```

Use another host port if necessary, for example `5001:5000`.

### Rebuild Compose services

``` bash
docker compose up -d --build
```

### Inspect Docker networks

``` bash
docker network ls
docker network inspect PROJECT_default
docker inspect CONTAINER_NAME
```

### Test Compose service-name resolution

``` bash
docker compose exec web getent hosts db
```

This requires the web container to be running. If it has exited, inspect
`docker compose logs web` first.

------------------------------------------------------------------------

## Last-minute command sequence

### Git

``` bash
git status
git add .
git commit -m "Describe the change"
git push origin main
```

### Standalone Docker application

``` bash
docker build -t app:v1 .
docker run -d --name app-container -p 5000:5000 app:v1
docker ps
curl http://localhost:5000
docker logs app-container
docker rm -f app-container
```

### Docker Compose application

``` bash
docker compose config
docker compose up -d --build
docker compose ps
docker compose logs -f
curl http://localhost:5000
docker compose down
```

### GitHub Actions

``` bash
gh workflow list
gh run list
gh run watch
gh run view --log
```

**Exam reminders:** Run commands from the correct project directory. Use
modern Compose syntax `docker compose` (with a space). If Docker socket
permissions fail, use `sudo` or configure Docker-group access as
explained above.
