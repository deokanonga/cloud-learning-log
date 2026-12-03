# Docker 2: my first Dockerfile, image and running app

## The problem
In Docker 1 I ran images other people made (nginx). My own app still only ran on my machine. To package it so it runs anywhere, I need a Dockerfile: the written recipe of everything the app needs.

## What I built
| Piece | Setting |
|---|---|
| Project folder | `~/flask-demo` with 3 files |
| `app.py` | tiny Flask app, returns a text on `/`, listens on `0.0.0.0` port 5000 |
| `requirements.txt` | one line: `flask` |
| `Dockerfile` | `FROM python:3.12-slim`, `WORKDIR /app`, `COPY . .`, `RUN pip install -r requirements.txt`, `CMD ["python", "app.py"]` |
| Image | `docker build -t myapp .` |
| Container | `docker run -d -p 8080:5000 myapp`, tested with `curl` and the browser |

## Steps
| Step | What I did | Why |
|---|---|---|
| 1 | Wrote `app.py` with nano | The app that Flask turns into a web server |
| 2 | Created `requirements.txt` with `echo "flask" > requirements.txt` | The list of libraries the app needs |
| 3 | Wrote the Dockerfile | The recipe: base image, folder, my files, libraries, start command |
| 4 | `docker build -t myapp .` | Docker follows the recipe step by step and freezes an image |
| 5 | `docker run -d -p 8080:5000 myapp` and `curl localhost:8080` | A container from my own image, reachable through the mapped port |
| 6 | Break 1: edited `app.py`, container still showed the old text | The image is frozen, my edit was only on the VM |
| 7 | Fix: `docker rm -f`, `docker build` again, `docker run` | A new image and a new container get the new code |
| 8 | Break 2: `docker run -d -p 8081:80 myapp` | Container is Up but curl gets nothing: nothing listens on port 80 inside |
| 9 | VM restarted by itself, then `docker ps -a` | Files and images survived, containers were Exited; `docker container prune` cleaned up |

## Breaks and wrong guesses
| What I thought | What is true | Why |
|---|---|---|
| `RUN` runs the container | `RUN` runs a command during the build (here `pip install`) and keeps the result in the image | Build time |
| `CMD` runs at build time | `CMD` is a note: it runs when a container starts | Start time |
| CMD is the slowest build step | `RUN pip install` is the slowest, it downloads Flask. `CMD` only writes a note | CMD does not run during the build |
| I changed the code in the container | I changed `app.py` on the VM. The container has its own copy made by `COPY . .` at build time | Rebuild the image to get new code |
| The app listens on 8080 or 8081 | The app listens on 5000 inside the container. 8080 and 8081 are VM ports | `-p HOST:CONTAINER` |
| The browser showed "Welcome to nginx" | An old cached page from the nginx test. `curl` showed the real answer | Test with curl first, then Ctrl+Shift+R |
| After the restart everything survived | Files and images survived. Containers existed but were `Exited (255)` | Running state is lost, disk is kept |

## What I learned
- A Dockerfile is the recipe. `docker build` follows it and freezes an image. `docker run` starts a container from the image
- `FROM`, `COPY`, `RUN` happen at build time. `CMD` happens when a container starts
- `0.0.0.0` means the app accepts connections from outside the container, which `-p` needs
- `-p HOST:CONTAINER`: the second number must match the port in `app.py`
- To get new code into a container: rebuild the image, start a new container
- `curl` skips the browser cache. A stopped container shows `Exited` in `docker ps -a`
- Also met: `echo`, `>` and `>>`, `wc`, `man`. A newline is an invisible character: `hello cloud` is 11 characters, 12 bytes with the newline

## I can explain
- Why an edited file does not change a running container
- The difference between `RUN` and `CMD` (to repeat, I got it wrong in the teach-back)
- Why a container can be Up while the page does not answer

## Command ladder, Day 5
echo (print text, adds a newline), `>` (put output in a file, replaces it), `>>` (add to the end of a file), wc (lines, words, bytes), man (the manual of a command).

## Next
- Redo the weak spots: RUN vs CMD, and which port number is which
- Thursday: Python placement check, CloudFormation lab, book the CloudOps exam for Tue Dec 8
