# Push a Docker image to ECR and look inside it

## The problem
My Project 4 image only exists on my practice VM. To run it in the cloud (ECS Fargate next), AWS needs to be able to pull it from a registry. The VM has no AWS credentials on purpose, so I used CloudShell, which is already signed in as my console user.

## What I did
| Piece | Setting |
|---|---|
| Registry | Amazon ECR, private repository project4-flask, us-east-2 |
| Where I pushed from | AWS CloudShell (no keys needed, it uses my console login) |
| Image | project4-flask:v6 (Flask + gunicorn, non-root appuser) |
| Size | 49.96 MB in ECR (compressed), 134 MB locally |

## Steps
| Step | What I did | Why |
|---|---|---|
| 1 | Created the private ECR repository | The place where the image will be stored |
| 2 | Recreated Dockerfile, app.py and requirements.txt in CloudShell and built the image | CloudShell has Docker, my VM has no AWS identity |
| 3 | Used `grep -n` and `sed -i` to find and fix two typos (`app.app` and a single `=`) | grep -n shows the line number, sed -i edits the file in place |
| 4 | Tested with `docker run -d --name test -p 5000:5000`, curl, `docker logs` | Prove the image works before pushing |
| 5 | Logged in with `aws ecr get-login-password \| docker login` | ECR is private, the token lasts 12 hours |
| 6 | `docker tag` then `docker push` | The tag adds the registry address to the name, the push uploads the layers |
| 7 | Checked the console: tag v6, size, digest matches the push output | Confirms the right image is stored |
| 8 | Opened a new CloudShell tab: local images were gone, so I pulled v6 from ECR | Shows why a registry exists |
| 9 | `docker run --rm -it <image> sh`, then `pwd`, `ls`, `cat`, `whoami` | Showed /app, the 3 files, and appuser |

## Breaks and wrong guesses
| What I thought | What is true | Why |
|---|---|---|
| `--name t` is a fine container name | Names need at least 2 characters | Docker's rule: first character letter or digit, then at least one more |
| I would see app.py and requirements.txt inside ECR | ECR only shows tag, size and digest | The files are packed in the image layers: run the image and open a shell to see them |
| I gave ECR my account number and password | The account number is just part of the registry address and the "password" is a temporary token | AWS knows who I am from CloudShell and hands out a 12-hour token |
| `-t` is enough to type inside a container | Without `-i` the container ignores my keyboard | `-i` keeps input open, `-t` gives a terminal, `-it` needs both |
| After a new CloudShell tab my image would still be there | Local Docker was empty and `docker run` failed with "pull access denied" | CloudShell storage for Docker is temporary: ECR keeps the image safe |
| Typing docker commands inside the container works | `docker: not found` | I was inside the container's shell, which has no Docker |

## What I learned
- ECR = private image registry in my account; push needs a login token, pull needs it too
- `docker tag` gives the same image an extra name (same ID, no copy)
- What I write after the image name replaces CMD for that one run
- Exam practice: cost domain quiz 4/10 (Cost Explorer, Budgets, Compute Optimizer, Savings Plans vs Spot, Trusted Advisor support plans). Next: look at these tools in the console.

## Check yourself
- Why can CloudShell push to ECR without keys but my VM cannot?
- What is the difference between `docker run image` and `docker run image sh`?
