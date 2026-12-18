<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS375/gh-pages/_pages/Activities/liascript-containers.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->
# Reproducible Environments with Docker

"It works on my machine" is the oldest bug in software engineering. Your laptop, a teammate's laptop and the server all have slightly different runtimes and libraries. A Docker image fixes the environment, so everyone runs the same thing.

**By the end of today you can:**

- Explain how a container gives a team one development and testing environment
- Share code and data with a container using bind mounts and named volumes
- Start a multi-service application with docker-compose
- Pull and run a published image, and explain what isolation protects

<details><summary>Speaker notes</summary>

Students wrote a Dockerfile in the [CI/CD deck](liascript-cicd.md). Today we use that image as the shared environment. Read the [Docker Getting Started Guide](https://docs.docker.com/get-started/) if you want more.

</details>

## Image, Container, Registry

| Term | What it is | Analogy | You make it with |
|---|---|---|---|
| Image | A read-only package of your app plus its libraries, runtime and dependencies | A class | `docker build` |
| Container | A running instance of an image, isolated from the host | An object | `docker run` |
| Registry | A shared library of images | A package repository, such as npm | `docker push` and `docker pull` (ghcr.io, Docker Hub) |

```
docker build -t myapp .        # build the image from the Dockerfile (see the CI/CD activity)
docker run -p 3000:3000 myapp  # run it, publishing container port 3000 to your machine
```

**Discuss:**

- Which term did `docker build` produce in the CI/CD deck? Which does `docker run` produce?
- Where does an image live before anyone runs it? How does a teammate on another laptop get your exact image?
- Why is pulling a tested image more reproducible than asking a teammate to "install Node 22 and run npm install"?

<details><summary>Speaker notes</summary>

A new teammate goes from a cloned repository to a running app in one command, with no local installs.

</details>

## See and Manage Containers

```
docker ps               # list running containers
docker ps -a            # list ALL containers, including stopped ones
docker images           # list the images you have built or pulled
docker logs <name>      # print the output (stdout/stderr) of a container
docker exec -it <name> sh   # open a shell INSIDE a running container, to look around
docker stop <name>      # stop a running container
docker rm <name>        # remove a stopped container
```

**Do:** Start your container, then use `docker ps`, `docker logs` and `docker exec -it <name> sh` to look at it from the inside. Run `ls` and `cat` to see the filesystem the way your app sees it. Docker Desktop shows the same information in its Containers and Images tabs.

<details><summary>Speaker notes</summary>

The exec shell is the most useful of these. It uses the command-line skills from the [git assignment](https://www.billmongan.com/Ursinus-CS375/Assignments/git).

</details>

## Share Folders: Bind Mounts and Volumes

An image is a frozen snapshot, but you edit code every few seconds. Share a folder between your computer and the container instead of rebuilding.

| Mechanism | Command | Use it for |
|---|---|---|
| Bind mount | `docker run -v "$(pwd):/app" myapp` | A folder on your computer, such as your repo. Edits show up in the container right away. Use it for source code in development |
| Named volume | `docker run -v appdata:/data myapp` | Storage that Docker manages and that survives after the container is deleted. Use it for data you must keep, such as a database file |

Two notes. Add a `.dockerignore` file, like `.gitignore`, so `node_modules`, `.git` and secrets are not copied into your image. To copy one file in or out of a running container, use `docker cp myfile.txt <name>:/app/`.

<details><summary>Speaker notes</summary>

Ask which mechanism a database should use. A named volume, because a bind mount ties the data to one laptop's folder layout.

</details>

## Start a Stack with docker-compose

Most applications are more than one process, such as an API and a database. A `docker-compose.yml` describes the whole stack.

<pre><code>version: "3.9"
services:
  api:
    build: .
    ports:
      - "3000:3000"
    volumes:
      - .:/usr/src/app
    environment:
      - NODE_ENV=development</code></pre>

```
docker compose up      # build and start every service defined in docker-compose.yml
docker compose down    # stop and remove them
```

**Discuss:**

- The line `- .:/usr/src/app` is a bind mount. If you edit `server.js` in your editor, what happens inside the running container?
- `ports: - "3000:3000"` maps a container port to a host port. How is that different from `EXPOSE` in a Dockerfile?
- What single command starts this stack? Why is committing this file better onboarding than a README that lists ten `docker` commands?

**Do:** Open the [Database MVC example](https://www.billmongan.com/Ursinus-CS375/assets/code-viewer.html?zip=https%3A%2F%2Fraw.githubusercontent.com%2FBillJr99%2FUrsinus-CS375%2Fgh-pages%2Ffiles%2Freplit%2FDatabaseMVCExample.zip&title=Database%20MVC%20Example). It has a real `Dockerfile` and this compose file. Run `docker compose up` on your copy and edit a source file to watch the bind mount work.

<details><summary>Speaker notes</summary>

Docker Compose is a tool you will use for the project. The file is a record of how to run the app, and it lives in the repository.

</details>

## Isolation: The Sandbox

A container is also a sandbox. It has its own filesystem, process list and network view, so a misbehaving program cannot casually reach the rest of your laptop. You can tighten it:

```
docker run --rm \
  -u 1000:1000 \
  --read-only \
  --cap-drop ALL \
  --memory 256m --cpus 0.5 \
  --network none \
  my-untrusted-tool
```

| Flag | What it protects against |
|---|---|
| `--rm` | Leftover containers and leftover state |
| `-u 1000:1000` | Running as root, so a break-out cannot act as root on the host |
| `--read-only` | Writing to the container's own filesystem |
| `--cap-drop ALL` | Linux capabilities the app does not need |
| `--memory 256m --cpus 0.5` | One container starving a shared server |
| `--network none` | All network access, which is right for code you do not trust |

**Discuss:**

- What can a compromised program inside this container not reach?
- Why is `--rm` a safety feature as well as a tidiness feature?
- Why is a locked-down container a safer place to try a dependency you do not trust, or a classmate's grader, than your bare laptop?

<details><summary>Speaker notes</summary>

Containers are the standard way to run untrusted code: a dependency under review, an autograder, or a CI job from a stranger. For your own app you keep networking and publish a port. Also add a non-root `USER` line to your Dockerfile and pin the base image to a specific tag.

</details>

## Publish and Pull

CI pushes your image to the GitHub Container Registry (`ghcr.io`) on every merge. You can also do it by hand, and pull what was published, which is how a deployment target uses your work:

```
# Publish (the manual version of what CI automates for you)
docker login ghcr.io                                  # authenticate (use a token, not your password)
docker build -t ghcr.io/OWNER/REPO:latest .           # build and name (tag) the image
docker push ghcr.io/OWNER/REPO:latest                 # upload it to the registry

# Consume it, anywhere -- a teammate's laptop, a lab server, the cloud
docker pull ghcr.io/OWNER/REPO:latest                 # download the exact tested image
docker run -p 3000:3000 ghcr.io/OWNER/REPO:latest     # run it
```

Docker Hub (`docker.io`) works the same way with a different host name. See the [Publishing and Deployment deck](liascript-deploy.md) for more.

<details><summary>Speaker notes</summary>

Deployment is a pull of an already tested artifact, not a rebuild on the production machine. Docs: [GitHub Container Registry](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry), [Storage](https://docs.docker.com/engine/storage/), [Compose](https://docs.docker.com/compose/), [Security](https://docs.docker.com/engine/security/).

</details>

## Your Turn

**Do:**

1. Pull the image your team published to `ghcr.io` and run it locally. Check that it behaves like `npm start` (or your project's start command).
2. Add a `docker-compose.yml` to your project, with a bind mount for the source and a named volume for any database. Commit it.
3. Add a `.dockerignore` and a non-root `USER` line to your Dockerfile. Rebuild and check the app still runs.
4. (Challenge) Run your image with `--read-only --cap-drop ALL --memory 256m`. Whatever breaks tells you what your app actually needs.
