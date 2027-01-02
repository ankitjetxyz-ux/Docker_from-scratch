# DOCKER – ARCHITECTURE AND PRACTICAL WORKING

## 1. What is Docker?

Docker is a containerization platform that allows us to package an application along with its required dependencies, libraries and runtime environment into a single portable unit called an image.

This image can be used to create containers on different compatible systems without manually configuring the application environment every time.

### Why do we need Docker?

Suppose we develop a Python application on a MacBook and want to run it on another computer.

Without Docker, we may need to:
- Install Python.
- Install required libraries.
- Configure the environment.
- Resolve version compatibility issues.
- Start the application manually.

With Docker, we package these requirements into an image and run it as a container.

---

## 2. Docker Architecture

```mermaid
flowchart TD
    A["User / Terminal"]
    B["Docker Client"]
    C["Docker Engine"]
    D["Images"]
    E["Containers"]
    F["Volumes"]
    G["Networks"]
    H["Docker Hub / GHCR"]

    A --> B
    B --> C
    C --> D
    C --> E
    C --> F
    C --> G
    D -->|Run| E
    D <-->|Push / Pull| H
    E --> F
    E --> G
```

### Main Components

1. Docker Client
   Accepts commands entered by the user in the terminal.

2. Docker Engine
   Processes commands and manages images, containers, networks and volumes.

3. Dockerfile
   Contains instructions for creating a Docker image.

4. Docker Image
   A packaged version of the application and its required environment.

5. Docker Container
   An instance created from a Docker image in which the application runs.

6. Docker Registry
   An online storage platform used to store and distribute Docker images.

7. Docker Volume
   Persistent storage that preserves application data independently of containers.

8. Docker Network
   Allows containers to communicate with each other.

On macOS, Docker Desktop manages a Linux virtual machine in which Linux containers run.

---

## 3. Overall Working Procedure

```mermaid
flowchart TD
    A["Write Application Code"]
    B["Create Dockerfile"]
    C["Build Docker Image"]
    D["Run Docker Container"]
    E["Access Application"]
    F["Store Data in Volume"]
    G["Connect Through Network"]
    H["Upload Image to Registry"]

    A --> B
    B --> C
    C --> D
    D --> E
    D --> F
    D --> G
    C --> H
```

The complete procedure involves writing an application, packaging it into an image, running it inside a container and managing its communication, storage and distribution.

---

# PART 1 – PULLING AN IMAGE

## What did we do?

We downloaded a lightweight Python image from Docker Hub.

## How did we do it?

```bash
docker pull python:3-alpine
docker images
```

## Why did we do it?

Our application requires Python to execute.

Instead of manually installing Python inside the container, we used an existing image containing Python and a lightweight Alpine Linux environment.

```mermaid
flowchart LR
    A["Docker Hub"] -->|docker pull| B["Local Python Image"]
```

Here:
- python represents the image name.
- 3 represents the Python major version.
- alpine represents a lightweight Linux distribution.

Docker stores the downloaded image locally so it can be reused.

---

# PART 2 – CREATING THE APPLICATION

## What did we do?

We created a simple Python web server that displays Hello World when accessed through a browser.

File name: app.py

```python
from http.server import BaseHTTPRequestHandler, HTTPServer

class Hello(BaseHTTPRequestHandler):
    def do_GET(self):
        self.send_response(200)
        self.end_headers()
        self.wfile.write(b"Hello World\n")

print("Running on port 8000", flush=True)

HTTPServer(("0.0.0.0", 8000), Hello).serve_forever()
```

## How does it work?

```mermaid
flowchart TD
    A["Browser sends HTTP request"]
    B["Python server receives request"]
    C["do_GET executes"]
    D["HTTP 200 response"]
    E["Hello World displayed"]

    A --> B --> C --> D --> E
```

- HTTPServer creates the web server.
- Port 8000 receives incoming requests.
- 0.0.0.0 allows the server to listen on all available network interfaces inside the container.
- do_GET handles incoming GET requests.
- 200 indicates a successful response.
- serve_forever keeps the server running.

## Why did we do it?

We needed a simple application to understand how Docker packages, executes and exposes an application.

---

# PART 3 – CREATING THE DOCKERFILE

## What did we do?

We created a Dockerfile containing instructions for packaging our Python application.

```dockerfile
FROM python:3-alpine

WORKDIR /app

COPY app.py .

EXPOSE 8000

CMD ["python", "app.py"]
```

## How does it work?

```mermaid
flowchart TD
    A["FROM python:3-alpine"]
    B["WORKDIR /app"]
    C["COPY app.py"]
    D["EXPOSE 8000"]
    E["CMD python app.py"]

    A --> B --> C --> D --> E
```

### Explanation

FROM python:3-alpine

Provides the Python runtime and lightweight Linux environment.

WORKDIR /app

Creates or selects the /app directory inside the image as the working directory.

COPY app.py .

Copies our local Python file into the working directory.

EXPOSE 8000

Documents the port used by the application.

CMD ["python", "app.py"]

Defines the default command executed when the container starts.

## Why did we do it?

The Dockerfile automates the process of preparing the application environment.

Whenever we need to rebuild the application, Docker follows these instructions.

---

# PART 4 – BUILDING A DOCKER IMAGE

## What did we do?

We converted the Dockerfile and application code into a Docker image.

```bash
docker build -t hello-app .
```

## How does it work?

```mermaid
flowchart TD
    A["Dockerfile"]
    B["app.py"]
    C["Python Base Image"]
    D["Docker Build"]
    E["hello-app Image"]

    A --> D
    B --> D
    C --> D
    D --> E
```

Command explanation:

- docker build creates an image.
- -t assigns a name to the image.
- hello-app is the image name.
- The dot represents the current directory as the build context.

## Why did we do it?

The image combines our application, Python environment and execution instructions into a reusable package.

We can create multiple containers using the same image.

Check available images:

```bash
docker images
```

---

# PART 5 – RUNNING A CONTAINER

## What did we do?

We created and started a container using the hello-app image.

```bash
docker run -d -p 8000:8000 --name hello hello-app
```

## How does it work?

```mermaid
flowchart TD
    A["hello-app Image"]
    B["Docker Container: hello"]
    C["Python Application"]
    D["Port 8000"]

    A -->|docker run| B
    B --> C
    C --> D
```

Command explanation:

- docker run creates and starts a container.
- -d runs the container in the background.
- -p connects the host port to the container port.
- --name assigns a container name.
- hello-app specifies the image to use.

## Why did we do it?

An image contains the packaged application.

A container provides the environment where the packaged application actually executes.

### Image and Container Relationship

```mermaid
flowchart TD
    A["hello-app Image"]
    B["Container 1"]
    C["Container 2"]
    D["Container 3"]

    A --> B
    A --> C
    A --> D
```

One image can create multiple independent containers.

Example:

Image = Class in programming.
Container = Object created from that class.

---

# PART 6 – PORT MAPPING

## What did we do?

We connected our MacBook's port to the application's container port.

```bash
-p 8000:8000
```

## How does it work?

```mermaid
flowchart TD
    A["Browser"]
    B["localhost:8000"]
    C["MacBook Port 8000"]
    D["Docker Port Mapping"]
    E["Container Port 8000"]
    F["Python Application"]
    G["Hello World"]

    A --> B --> C --> D --> E --> F --> G
```

The general syntax is:

```bash
-p HOST_PORT:CONTAINER_PORT
```

Example:

```bash
-p 8001:8000
```

Here:
- 8001 is the MacBook port.
- 8000 is the container port.

The browser accesses localhost:8001, and Docker forwards the request to port 8000 inside the container.

## Why did we do it?

Containers have their own network environments.

Port mapping allows an application running inside a container to be accessed from the host machine.

### Running multiple containers

```mermaid
flowchart TD
    A["MacBook"]
    B["localhost:8000"]
    C["localhost:8001"]
    D["hello Container:8000"]
    E["dev Container:8000"]

    A --> B --> D
    A --> C --> E
```

Both containers can internally use port 8000 because their network environments are separate.

However, they require different published host ports when using the same host address.

---

# PART 7 – TESTING AND MANAGING CONTAINERS

## What did we do?

We checked whether the application was running successfully.

```bash
curl http://localhost:8000
```

Expected output:

```text
Hello World
```

We also used different commands to manage containers.

```bash
docker ps
docker ps -a
docker logs hello
docker inspect hello
docker stop hello
docker start hello
docker restart hello
```

### Container Lifecycle

```mermaid
flowchart TD
    A["Image"]
    B["Created"]
    C["Running"]
    D["Stopped"]
    E["Removed"]

    A -->|Create| B
    B -->|Start| C
    C -->|Stop| D
    D -->|Start| C
    D -->|Remove| E
```

### Important Commands

docker ps
Displays running containers.

docker ps -a
Displays running and stopped containers.

docker logs hello
Displays application output and errors.

docker inspect hello
Displays detailed container information.

docker stop hello
Stops application execution.

docker start hello
Starts an existing stopped container.

docker restart hello
Restarts the container.

docker rm hello
Removes a stopped container.

## Why did we do it?

Container management allows us to monitor applications, identify errors, restart services and remove unnecessary containers.

---

# PART 8 – DOCKER NETWORKING

## What did we do?

We created a Docker network to allow multiple containers to communicate.

```bash
docker network create my-network

docker network connect my-network hello
```

We can test communication using another container.

```bash
docker run --rm --network my-network python:3-alpine wget -qO- http://hello:8000
```

## How does it work?

```mermaid
flowchart TD
    A["Docker Network: my-network"]
    B["Client Container"]
    C["hello Container"]
    D["Python Server"]

    A --- B
    A --- C
    B -->|HTTP Request| C
    C --> D
    C -->|Hello World| B
```

Both containers are connected to the same user-defined network.

Docker provides internal name resolution, allowing one container to communicate with another using its container name.

Example:

```text
http://hello:8000
```

## Why did we do it?

Real-world applications usually contain multiple services.

For example:

```mermaid
flowchart TD
    A["Frontend Container"]
    B["Backend Container"]
    C["Database Container"]

    A -->|API Request| B
    B -->|Database Query| C
    C -->|Data| B
    B -->|Response| A
```

Docker networking allows these services to communicate without requiring manually assigned IP addresses.

---

# PART 9 – DOCKER COMPOSE

## What did we do?

We used a YAML configuration file to automate container creation and management.

File name: compose.yaml

```yaml
services:
  web:
    build: .
    ports:
      - "8000:8000"
```

Start the application:

```bash
docker compose up -d --build
```

Check the application:

```bash
docker compose ps
docker compose logs
```

Stop and remove the Compose containers:

```bash
docker compose down
```

## How does it work?

```mermaid
flowchart TD
    A["compose.yaml"]
    B["Docker Compose"]
    C["Build Image"]
    D["Create Network"]
    E["Create Container"]
    F["Configure Ports"]
    G["Start Application"]

    A --> B
    B --> C
    B --> D
    C --> E
    D --> E
    E --> F --> G
```

## Why did we do it?

Without Docker Compose, we execute separate commands for building images, creating networks, configuring volumes and starting containers.

Docker Compose allows us to define these configurations in a single file and manage them together.

This becomes particularly useful when applications have multiple services.

Example:

```mermaid
flowchart TD
    A["Docker Compose"]
    B["Frontend"]
    C["Backend"]
    D["Database"]
    E["Persistent Volume"]

    A --> B
    A --> C
    A --> D
    B --> C
    C --> D
    D --> E
```

---

# PART 10 – DOCKER HUB AND GITHUB CONTAINER REGISTRY

## What did we do?

The registry exercise demonstrates how to upload Docker images to an online registry so they can be downloaded and executed on other computers.

## Docker Hub Commands

```bash
docker login

docker tag hello-app username/hello-app:v1

docker push username/hello-app:v1
```

## GitHub Container Registry Commands

```bash
docker login ghcr.io -u ankitjetxyz-ux

docker tag hello-app ghcr.io/ankitjetxyz-ux/hello-app:v1

docker push ghcr.io/ankitjetxyz-ux/hello-app:v1
```

## How does it work?

```mermaid
flowchart TD
    A["Developer Computer"]
    B["Local Docker Image"]
    C["Docker Registry"]
    D["Another Computer"]
    E["Running Container"]

    A --> B
    B -->|Push| C
    C -->|Pull| D
    D -->|Run| E
```

### Important Operations

Login
Authenticates the user with the registry.

Tag
Assigns a repository name and version to an image.

Push
Uploads the image to the registry.

Pull
Downloads the image from the registry.

## Why did we do it?

Registries make it easy to distribute applications across different systems.

Other developers can download and execute the same packaged application without manually configuring its dependencies.

A Docker registry serves a similar distribution purpose for images as GitHub repositories do for source code.

---

# PART 11 – DOCKER VOLUMES

## What is the problem?

Normally, files created inside a container's writable layer are removed when that container is deleted.

Suppose we have a student management application.

The application stores:
- Student names.
- Messages.
- Saved entries.
- JSON data.

If all this data is stored inside the container's writable layer, removing the container also removes that data.

## Without Volume

```mermaid
flowchart TD
    A["Container"]
    B["Application"]
    C["Student JSON Data"]
    D["Delete Container"]
    E["Data Lost"]

    A --> B --> C --> D --> E
```

## Solution – Docker Volume

A Docker volume provides storage managed independently of the container lifecycle.

```mermaid
flowchart TD
    A["Container"]
    B["Application"]
    C["Docker Volume"]
    D["Student JSON Data"]

    A --> B
    B <-->|Read and Write| C
    C --> D
```

Even if the container is removed, the named volume remains available until explicitly deleted.

---

## Creating a Docker Volume

```bash
docker volume create mydata
docker volume ls
docker volume inspect mydata
```

This creates a named storage location called mydata.

## Writing Data into the Volume

```bash
docker run --rm -v mydata:/data python:3-alpine sh -c "echo saved > /data/note.txt"
```

### What happens internally?

1. Docker creates a temporary container.
2. The mydata volume is connected to /data.
3. The application creates note.txt.
4. The word saved is written into the file.
5. The container is automatically removed.
6. The volume continues to exist.

## Reading Data Using Another Container

```bash
docker run --rm -v mydata:/data python:3-alpine cat /data/note.txt
```

Output:

```text
saved
```

## Architecture of the Experiment

```mermaid
flowchart TD
    A["Container 1"]
    B["Write note.txt"]
    C["Volume: mydata"]
    D["Container 1 Removed"]
    E["Container 2"]
    F["Read note.txt"]
    G["Output: saved"]

    A --> B --> C
    B --> D
    E --> F
    F --> C
    C --> G
```

## What did we learn?

The first container was deleted, but the second container successfully accessed the previously stored data.

This confirms that Docker volumes preserve data independently of containers.

---

# PART 12 – STUDENT NOTES APPLICATION USING VOLUMES

## Objective

To understand persistent storage using an actual application that stores student information.

The application provides the following features:

- Add student names and messages.
- Display saved entries.
- Delete individual entries.
- Store information in a JSON file.
- Preserve information using Docker volumes.

## Architecture

```mermaid
flowchart TD
    A["User"]
    B["Web Browser"]
    C["Student Notes Container"]
    D["Application Logic"]
    E["JSON File"]
    F["student_notes_data Volume"]

    A --> B --> C --> D
    D <-->|Read and Write| E
    E --- F
```

The important configuration inside compose.yaml is:

```yaml
volumes:
  - student_notes_data:/app/data
```

Here:

student_notes_data
Represents the Docker-managed named volume.

/app/data
Represents the storage directory inside the container.

Whenever the application writes a JSON file inside /app/data, the data is stored in the mounted volume.

---

## Practical Procedure

### Step 1 – Start the application

```bash
docker compose up -d --build
```

Docker builds the image, creates the container and connects the volume.

### Step 2 – Add student information

Example:

```text
Name: Ankit
Message: Learning Docker
```

The application stores this information inside a JSON file in the mounted volume.

### Step 3 – Remove the container

```bash
docker compose down
```

The application container is removed.

The named volume remains available.

### Step 4 – Recreate the container

```bash
docker compose up -d
```

Docker creates a new container and reconnects the same named volume, provided the same Compose project and volume configuration are used.

### Step 5 – Verify the data

The previously stored student information should still be available.

```mermaid
flowchart TD
    A["Original Container"]
    B["Save Student Information"]
    C["Persistent Volume"]
    D["Remove Original Container"]
    E["Create New Container"]
    F["Reconnect Same Volume"]
    G["Previous Data Available"]

    A --> B --> C
    B --> D --> E --> F
    C --> F
    F --> G
```

## Why is this important?

Applications and containers may be updated, replaced or removed frequently.

Important information such as student records, database files and uploaded documents should survive these changes.

Docker volumes provide this persistent storage.

Important:

```bash
docker compose down
```

Removes Compose containers while preserving named volumes by default.

```bash
docker compose down -v
```

Also removes associated Compose-managed volumes, which can permanently delete stored information.

---

# PART 13 – BIND MOUNTS

## What is a Bind Mount?

A bind mount connects an existing folder on our computer directly to a directory inside a container.

```bash
docker run -d -p 8001:8000 --name dev -v "$PWD":/app:ro hello-app
```

## How does it work?

```mermaid
flowchart TD
    A["MacBook Project Folder"]
    B["Local app.py"]
    C["Bind Mount"]
    D["Container /app"]
    E["Python Application"]

    A --> B --> C --> D --> E
```

Command explanation:

- -v connects storage.
- $PWD represents the current directory.
- /app represents the directory inside the container.
- ro means read-only access inside the container.

## Why did we use it?

Bind mounts allow developers to edit local source code and make those changes available inside the container without rebuilding the image every time.

The running application may still require a restart or automatic reload to execute the updated code.

## Important Observation

If we mount an empty directory over /app, the existing files inside /app become hidden.

Therefore, if the local folder does not contain app.py, Python produces the following error:

```text
python: can't open file '/app/app.py'
```

This is why the correct project directory and folder permissions are important.

---

# PART 14 – VOLUME VS BIND MOUNT

| Feature | Docker Volume | Bind Mount |
|---|---|---|
| Managed by | Docker | User |
| Storage location | Docker-managed storage | Existing host folder |
| Main purpose | Persistent application data | Sharing local files |
| Common use | Database and JSON files | Development and source code |
| Survives container removal | Yes | Yes |
| Example | mydata:/data | $PWD:/app |

---

# PART 15 – PROBLEMS FACED DURING THE PRACTICAL

## 1. Dockerfile Not Found

Error:

```text
failed to read dockerfile
```

Reason:
The Dockerfile was missing from the current build directory.

Solution:
Navigate to the correct project folder and verify the Dockerfile.

```bash
pwd
ls
```

## 2. Port Already Allocated

Error:

```text
Bind for 0.0.0.0:8000 failed
```

Reason:
Another container was already using host port 8000.

Solution:
Use another available host port.

```bash
-p 8001:8000
```

## 3. Container Name Already in Use

Reason:
A previous container already exists with the same name, even if it has stopped.

Solution:
Remove the old practice container or use another name.

```bash
docker rm -f dev
```

## 4. Operation Not Permitted

Reason:
The terminal could not access the current directory.

Solution:
Check macOS folder permissions or use an accessible directory inside the home folder.

## 5. Application File Missing

Reason:
A bind mount hid the original /app directory, and the mounted folder did not provide app.py.

Solution:
Mount the correct application folder containing app.py.

## 6. Container Exited Immediately

Reason:
The main application process stopped or encountered an error.

Solution:
Inspect the container status and logs.

```bash
docker ps -a
docker logs dev
```

---

# PART 16 – COMPLETE DOCKER ARCHITECTURE

```mermaid
flowchart TD
    A["Developer"]
    B["Application Code and Dockerfile"]
    C["Docker Engine"]
    D["Docker Image"]
    E["Docker Registry"]
    F["Docker Container"]
    G["Python Web Server"]
    H["Browser"]
    I["Docker Network"]
    J["Other Containers"]
    K["Docker Volume"]
    L["Persistent Data"]

    A --> B
    B -->|Build| C
    C --> D
    D <-->|Push / Pull| E
    D -->|Run| F
    F --> G
    H <-->|Port Mapping| G
    F --> I
    I --> J
    F <-->|Read / Write| K
    K --> L
```

---

# PART 17 – COMPLETE WORKING IN SIMPLE WORDS

1. We wrote a Python application to provide a web service.

2. We selected a Python base image because our application requires Python to execute.

3. We created a Dockerfile to define the application environment and execution instructions.

4. We built a Docker image containing the application and its required environment.

5. We created a container from the image to run the application.

6. We mapped ports to access the application from our browser.

7. We used Docker commands to monitor and manage containers.

8. We studied Docker networks to understand communication between multiple containers.

9. We used Docker Compose configuration to simplify application deployment.

10. We studied Docker registries to understand how images can be distributed across different computers.

11. We created Docker volumes to preserve data independently of containers.

12. We studied bind mounts to understand how local files can be shared with containers.

13. We examined how persistent storage allows applications to retain information after container recreation.

---

# FINAL REVISION

Dockerfile  → How to build the application.

Image       → Packaged application.

Container   → Running instance of the image.

Port        → Access to the application.

Network     → Communication between containers.

Volume      → Persistent application data.

Bind Mount  → Sharing local files with containers.

Compose     → Managing multiple configurations together.

Registry    → Storing and distributing images.

---

# CONCLUSION

Docker simplifies application development, packaging, execution and deployment by providing isolated and reproducible application environments.

The main principle of Docker is to separate the application package, running environment and persistent data.

Images contain the application.
Containers execute the application.
Networks connect applications.
Volumes preserve application data.
Registries distribute application images.
Docker Compose manages these components together.

This allows applications to be developed, tested, updated and deployed efficiently across compatible computing environments.


---

## Map lab -2
### (Part 1-7)

```bash
docker --version
docker info

docker pull python:3-alpine
docker images

mkdir -p hello-docker
cd hello-docker

cat > app.py <<'EOF'
from http.server import BaseHTTPRequestHandler, HTTPServer

class Hello(BaseHTTPRequestHandler):
    def do_GET(self):
        self.send_response(200)
        self.end_headers()
        self.wfile.write(b"Hello World\n")

print("Running on port 8000", flush=True)

HTTPServer(("0.0.0.0", 8000), Hello).serve_forever()
EOF

cat > Dockerfile <<'EOF'
FROM python:3-alpine

WORKDIR /app

COPY app.py .

EXPOSE 8000

CMD ["python", "app.py"]
EOF

docker build -t hello-app .
docker images

docker rm -f hello 2>/dev/null || true

docker run -d -p 8000:8000 --name hello hello-app

docker ps
docker logs hello

sleep 2

curl http://localhost:8000
```

<img width="1470" height="956" alt="image" src="https://github.com/user-attachments/assets/d6587d53-d987-49a7-978b-6fc92a03d627" />


<img width="1003" height="676" alt="image" src="https://github.com/user-attachments/assets/eb53eded-d58e-4e8a-bd10-ecac685ced12" />


<img width="1470" height="956" alt="image" src="https://github.com/user-attachments/assets/ab925d96-9538-4829-a4a3-28c5127910ac" />


<img width="1470" height="956" alt="image" src="https://github.com/user-attachments/assets/a076c60b-0227-49fe-a409-874c8bf5b1ea" />

---

### Part (8-10)

```bash
curl http://localhost:8000

docker ps
docker ps -a
docker images
docker logs hello

docker stop hello
docker start hello
docker restart hello

docker network create mynetwork
docker network ls
docker network connect mynetwork hello
docker network inspect mynetwork

docker run --rm --network mynetwork curlimages/curl http://hello:8000

docker stop hello

cat > compose.yaml <<'EOF'
services:
  web:
    build: .
    ports:
      - "8000:8000"
EOF

docker compose up -d --build
docker compose ps

sleep 2

curl http://localhost:8000

docker compose logs
docker compose down

docker volume create mydata
docker volume ls

docker run --rm -v mydata:/data alpine sh -c "echo Hello > /data/test.txt"

docker run --rm -v mydata:/data alpine cat /data/test.txt

docker volume inspect mydata

docker login

read "DOCKER_USER?Enter Docker Hub username: "

docker tag hello-app "$DOCKER_USER/hello-app:latest"
docker push "$DOCKER_USER/hello-app:latest"

docker login ghcr.io -u ankitjetxyz-ux

docker tag hello-app ghcr.io/ankitjetxyz-ux/hello-app:latest
docker push ghcr.io/ankitjetxyz-ux/hello-app:latest

docker images
docker ps -a
docker network ls
docker volume ls

: 'Optional cleanup commands
docker rm -f hello
docker network rm mynetwork
docker volume rm mydata
docker rmi hello-app
'
```

---
<img width="1470" height="956" alt="image" src="https://github.com/user-attachments/assets/302fb9f6-2aa7-439c-b2b6-a3d765a34ef6" />


<img width="1470" height="956" alt="image" src="https://github.com/user-attachments/assets/5f4cc31b-5347-43ff-bacc-d5d0854be126" />




<img width="1470" height="956" alt="image" src="https://github.com/user-attachments/assets/e6bcde52-f82e-457e-809e-3b896aa716a1" />
