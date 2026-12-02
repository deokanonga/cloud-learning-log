# Docker 1: images, containers and ports

## The problem
My inquiry code works on my machine, but could break on a server with a different Python or missing libraries. A container packages the app so it runs the same way everywhere. I started with the basics before building my Flask app (Project 4).

## What I built
| Piece | Setting |
|---|---|
| Docker Engine | Installed in my Ubuntu VM (`docker.io`), user added to the `docker` group |
| First container | `docker run hello-world` |
| Web server container | `docker run -d -p 8080:80 nginx`, page opened at localhost:8080 |
| Second container | `docker run -p 8081:80 nginx` in the foreground, tested with `curl` |

## Steps
| Step | What I did | Why |
|---|---|---|
| 1 | Installed Docker and ran hello-world | Docker pulled the image from Docker Hub, created a container and ran it |
| 2 | `docker ps`, `docker ps -a`, `docker images` | Running containers, all containers, stored images |
| 3 | `docker rm` the two hello-world containers | Containers are deleted, the image stays |
| 4 | Ran nginx with `-d -p 8080:80`, opened the page | A container that keeps running, reachable through the mapped port |
| 5 | Ran the same command again | `port is already allocated`: one host port serves one container |
| 6 | Ran nginx in the foreground on 8081 and used `curl` | Without `-d` the terminal shows the container's live log, Ctrl+C stops it |
| 7 | `docker pull alpine` | An image can exist without any container |
| 8 | `docker container prune`, `docker stop`, `docker rm` | Cleanup; `rm -f` stops and removes in one step |

## Breaks and wrong guesses
| What I thought | What is true | Why |
|---|---|---|
| An image is the environment where a container runs | The image is the frozen package (app plus what it needs). The container is the running copy made from it | One image can create many containers, like portions of one frozen meal |
| `run` runs the container inside the image | `run` creates a container from the image and starts it | `run` = `create` + `start` |
| Deleting a container deletes its image | The image stays | The image is the template |
| `docker run -p 8080:81 nginx` fixes the port clash | The first number is the VM port, so 8080 was still taken. nginx listens on 80 inside | Format is HOST:CONTAINER |
| `firefox` in the terminal is fine | Without `&` it blocks the terminal | A foreground command holds the prompt |
| `docker nginx` creates an image | Docker needs a verb: `pull` downloads an image, `build` makes one from a Dockerfile | An image needs no container |
| A leftover container from a failed port clash is not a problem | It shows as `Created`: create worked, start failed | `docker container prune` removes stopped ones |

## What I learned
- Image = frozen package, container = a running copy. `docker run` creates and starts a container from an image
- `-d` runs in the background, `-p HOST:CONTAINER` connects a VM port to a container port
- `docker ps` (running), `docker ps -a` (all), `docker images`, `docker rm`, `docker rm -f`, `docker stop`, `docker pull`, `docker container prune`
- Names must match exactly (gifted_turing, not gifted-turing)
- Containers share the host kernel, so they are small and start in seconds, unlike a VM

## I can explain
- Why a port clash happens and how to fix it
- Why `docker rm` refuses a running container
- Why `docker pull` makes no container

## Command ladder, Day 4
head, tail, less. Also met: the pipe (`curl -s https://www.deokanonga.com | less`), `gsettings`, `curl`.

## Next
- Docker 2: write a Dockerfile and build my first image
- Thursday afternoon: CloudFormation lab, then finish the Route 53 labs and delete the test records
- CloudOps exam: Tue Dec 8
