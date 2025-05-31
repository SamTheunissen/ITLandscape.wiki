# Docker
Everyone who works in IT has met this conversation at least once in their career:

> Employee A: Your project does not work.
>
> Employee B: It does, watch it function on my PC.
>
> Employee A: It doesn't work on mine however. We can't ship your PC to the client, so fix it.


But what if i told you that these days you can ship your PC to the client. Not literally of course but in a so called "container".
Docker offers us a way to be able to let programs run in controlled enviroments so no external factors like drivers, installed programs or even operating systems can impede the function of this/these program(s).
## What is Docker
So as described above Docker allows the use of containers so that developers can package applications and their dependencies into lightweight, portable containers. These containers can run consistently across different environments, making software deployment more reliable and efficient.
### The company
dotCloud Inc., an American Platform-as-a-Service (PaaS) company, was founded by Kamel Founadi, Solomon Hykes, and Sebastien Pahl in 2008. 

In March 2013, Solomon Hykes introduced Docker as an open-source project during a tech conference (PyCon). It provided a simplified, developer-friendly way to package applications and their dependencies into containers. This innovation made container technology accessible and practical for a broader audience, leading to their rapid rise and eventual rebranding of dotCloud to Docker, Inc. later that year.

Docker was estimated to be valued at over $1 billion, making it what is called a "unicorn company", after a $95 million fundraising round in April 2015.

In November 2019, Mirantis, a cloud computing company, acquired Docker's enterprise business.
## Why is Docker
The core idea behind Docker was to create a lightweight, portable, and consistent way to package and run applications, regardless of the environment in which they are executed. This idea emerged from a common pain point in software development: the phrase "it works on my machine"—indicating that software might behave differently on different systems due to inconsistencies in configuration, dependencies, or operating systems.

The primary advantages are:
1. Consistency Across Environments
2. Lightweight Isolation
3. Portability

## How to install Docker

Docker can be installed from their official website. The steps to follow are:

1. Go to the Docker Downloads page.
2. Choose your operating system (Windows, macOS, or Linux).
3. Download the installer.

Then they change depending on your OS:
### Windows
1. Open the installer
2. Follow the installation wizard
3. Restart your computer if prompted
4. After installation, Docker Desktop will launch automatically
### Apple
1. Drag Docker into your Applications folder
2. Open Docker Desktop
3. Allow security permissions if requested
### Linux
For linux this is best done via their bash terminal:
```bash
# Add Docker's official GPG key:
sudo apt-get update
sudo apt-get install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo \"${UBUNTU_CODENAME:-$VERSION_CODENAME}\") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update

# Install the latest version
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

## Usage
Below will be some commands you can run after installing docker
### Install check
```bash 
docker --version
```
![afbeelding](https://github.com/user-attachments/assets/24ebecfd-a66c-43c6-ba02-a21569046ced)
### Other commands

| Command                    | Description                    |
| -------------------------- | ------------------------------ |
| `docker pull <image>`      | Download image from Docker Hub |
| `docker images`            | List all local images          |
| `docker rmi <image>`       | Remove one or more images      |
| `docker build -t <name>` | Build image from Dockerfile    |
| `docker run <image>`               | Run a container from an image           |
| `docker ps`                        | List running containers                 |
| `docker kill <container_id>`       | Stop a container             |
| `docker start <container_id>`      | Start a stopped container               |
| `docker restart <container_id>`    | Restart a container                     |
| `docker rm <container_id>`         | Remove a stopped container              |
| `docker logs <container_id>`    | View container logs               |
| `docker inspect <container_id>` | Show detailed container info      |
| `docker volume ls`                 | List volumes               |
| `docker volume rm <volume>`        | Remove volume              |
| `docker network ls`                | List networks              |
| `docker network inspect <network>` | Inspect a specific network |

### Parameters
Some of these commands have additional parameters you can include by adding a flag to it. Below is a table with some of them.
| Flag     | Description                                 |
| -------- | ------------------------------------------- |
| `-d`     | Run container in detached (background) mode |
| `-p`     | Map ports (e.g., `-p 8080:80`)              |
| `--name` | Assign a name to the container              |
| `--rm`   | Automatically remove container on exit      |
| `-v`     | Mount volume (e.g., `-v host:container`)    |

## Dockerfiles

A Dockerfile is a simple text file that contains a series of instructions and commands used to automate the process of building a Docker image. Each instruction in a Dockerfile is executed in order, and each one modifies the image in a specific way.
In essence, a Dockerfile is like a recipe for creating a Docker container image. 

### How Dockerfiles work
When you run the command "docker build" using a Dockerfile, Docker reads through the file, executes each instruction, and creates an image layer for each instruction. Each layer represents a modification made to the image during the build process.
Docker caches each layer, so if a layer hasn’t changed, Docker reuses the cache to speed up the build process.
After all instructions are processed, Docker assembles the final image, which can then be run as a container.

Here’s an overview of some key instructions you’ll find in a Dockerfile:

* FROM: Specifies the base image for the container 

* RUN: Executes commands inside the image during the build 

* COPY: Copies files from the host machine into the image 

* ADD: Similar to COPY, but it can also handle URLs and tarballs

* WORKDIR: Sets the working directory for subsequent commands 

* CMD: Defines the default command to run when the container starts 

* ENTRYPOINT: Specifies a command that always runs when the container starts, often used to configure the container’s default behavior

* EXPOSE: Specifies which network ports the container should listen to 

### Example

```bash
FROM python:3.12
WORKDIR /usr/local/app

# Install the application dependencies
COPY requirements.txt ./
RUN pip install --no-cache-dir -r requirements.txt

# Copy in the source code
COPY src ./src
EXPOSE 5000

# Setup an app user so the container doesn't run as the root user
RUN useradd app
USER app

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8080"]
```
## Docker Compose
You may have noticed that it can be quite cumbersome to manage many different containers showing up in your dashboard or terminal. Thankfully Docker Inc. made a tool to streamline managing multiple containers. This tool allows you to start and stop multiple containers at once.

## Example
```bash
include:
   - infra.yaml
services:
  web:
    build: .
    ports:
      - "8000:5000"
    develop:
      watch:
        - action: sync
          path: .
          target: /code
```