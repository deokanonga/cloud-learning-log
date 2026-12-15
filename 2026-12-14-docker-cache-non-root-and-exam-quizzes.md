# Docker image cache, non-root container, gunicorn and five exam quizzes

## The problem
Project 4 packages my Flask app as a Docker image. My first Dockerfile worked, but a one-line code change reinstalled Flask on every rebuild, the container ran as root, and it used Flask's built-in development server. In parallel I am preparing a CloudOps retake, so I used the same day for diagnostic quizzes on the exam domains.

## What I did
| Piece | Setting |
|---|---|
| Base image | python:3.12-slim |
| App | Flask, app.py answers with a version text on port 5000 |
| Image names | project4 with tags v1 to v6 |
| Server | gunicorn 27.0.1 (production), instead of Flask's built-in server |
| Container | started with a name and a port mapping (VM port : container port) |
| Quizzes | Domain 1 (7/10, second set), Domain 2 (9/10), Domain 3 (9/10), Domain 4 (8/10), Domain 5 (8/10) |

## Steps
| Step | What I did | Why |
|---|---|---|
| 1 | Made a project folder and copied the Flask demo in | Start clean, keep the demo untouched |
| 2 | Read the Dockerfile line by line and marked build-time lines (FROM, WORKDIR, COPY, RUN) and the start-time line (CMD) | RUN runs while the image is built, CMD runs when the container starts |
| 3 | Built the image and ran the container with a port mapping, then called it with curl | Proves the image works end to end |
| 4 | Changed one line of app.py and rebuilt | The cache broke at COPY, so pip reinstalled Flask: slow |
| 5 | Moved `COPY requirements.txt .` and `RUN pip install` before `COPY . .` | The package list rarely changes, so the pip layer stays cached |
| 6 | Rebuilt after another code change | Steps 1 to 4 said "Using cache", only the code copy reran |
| 7 | Added a normal user and `USER appuser`, then ran `whoami` in both images | The old image printed root, the new one printed appuser |
| 8 | Ran the new image and called it with curl | The app still works as a normal user |
| 9 | Wrapped `app.run(...)` in `if __name__ == "__main__":`, added gunicorn to requirements.txt and changed CMD to start gunicorn | Gunicorn imports app.py, so Flask's own server must not start at import time |
| 10 | Built v6, ran it, read the logs | The log shows gunicorn starting a worker as appuser, and no development-server warning |

## Breaks and wrong guesses
| What I thought | What is true | Why |
|---|---|---|
| Changing one line of app.py only reruns the last steps | Every step after the first changed one reruns, so pip reran too | Docker checks layers from the top: one changed layer invalidates all later layers |
| `--no-cache-dir` is about the Docker build cache | It tells pip not to keep its download cache in the image | Two different caches, and the flag only makes the image smaller |
| The image and the container are the same thing | The Dockerfile is the recipe, the image is the frozen result, the container is a running copy | Many containers can start from one image |
| `docker build -t project4:v3` needs no folder | It needs the final dot (the build folder) | Without it: "requires 1 argument" |
| A typo in the image name is a login problem | The error "pull access denied" really meant "no image with that name on this machine" | Docker looks locally first, then tries Docker Hub |
| curl printed nothing | It printed the text, but the next prompt started on the same line | The app sends no line break, so adding `; echo` makes it readable |
| Adding gunicorn to requirements.txt only reruns the pip step | The pip step and every step after it reran (including the useradd step) | A changed layer invalidates all later layers, even those whose own text did not change |

## What I learned
- The right number in `-p VM:CONTAINER` must match the port the app listens on, the left number is my choice
- `COPY <what> <where>`: the first dot means the whole build folder, a file name means one file, the second dot is the working folder inside the image
- A base image is a ready-made frozen image, and mine stays frozen until I rebuild it
- Layer order is a design choice: slow, rarely changing steps first, fast, often changing steps last
- Never run the app as root inside the container
- Flask is the framework, gunicorn is the production server that runs it: several workers, restarts a worker if it crashes
- `__name__` is `"__main__"` only when the file is run directly, so the guard keeps `app.run` from starting when gunicorn imports the file
- In `app:app` the first part is the file name and the second part is the variable in it
- Exam memory aids: Config = what changed, CloudTrail = who, CloudWatch = how it performs, X-Ray = where a request is slow; launch template = how to launch, Image Builder = how to make the image; Transit Gateway = one hub for many networks, Direct Connect = private line, VPN = encrypted tunnel over the internet

## I can explain
- Why the order of lines in a Dockerfile changes how long a rebuild takes
- The difference between a Dockerfile, an image and a container
- Why a container should not run as root and how to prove which user it runs as
- What `-p 8080:5000` means and which number must match the app
- Why a production server like gunicorn is used instead of Flask's built-in one, and what the `if __name__ == "__main__"` guard does

## Next
- Push the image to ECR from CloudShell, then a one-day ECS Fargate run
- Timed mock exam on Thu Dec 17, second mock on Sun Dec 20
