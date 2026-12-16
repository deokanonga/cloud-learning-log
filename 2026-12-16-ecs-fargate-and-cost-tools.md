# Run my container on ECS Fargate and explore the AWS cost tools

## The problem
My Docker image was stored in ECR but nothing ran it. I needed to run it in the cloud with no servers to manage, prove it works from the internet, and clean everything up the same day. In parallel I am preparing a CloudOps retake, and I had never opened the AWS cost tools, only learned their definitions.

## What I did
| Piece | Setting |
|---|---|
| Cluster | ECS cluster, Fargate only |
| Task definition | Fargate, Linux/X86_64, 0.25 vCPU, 0.5 GB, one container from the ECR image, container port 5000, execution role ecsTaskExecutionRole |
| Run | One task in the default VPC, new security group allowing TCP 5000, public IP on |
| Result | Browser showed "Version 4" from the running task |
| Cleanup | Task stopped, cluster deleted, task definition deregistered, security group deleted. ECR repository and the free execution role kept |
| Cost tools | Cost and usage page, Budgets, Trusted Advisor, Compute Optimizer |
| Quiz | Cost domain retry: 4/10 the day before, 8/10 after one day |

## Steps
| Step | What I did | Why |
|---|---|---|
| 1 | Retook the cost quiz (Cost Explorer, Budgets, Compute Optimizer, Savings Plans vs Spot, Trusted Advisor) | Check what stuck after yesterday's 4/10 |
| 2 | Opened Cost and usage, Budgets, Trusted Advisor and Compute Optimizer in my own account | Definitions are not enough: I needed to see the screens |
| 3 | Found my budget alert email was Inactive and verified it | Unverified recipients do not receive alerts |
| 4 | Created the cluster | A group to run tasks in |
| 5 | Created the task definition | The run settings (what the docker run flags were) |
| 6 | Ran the task, opened port 5000 on the security group, tested the public address | Fargate pulled the image from ECR and ran it |
| 7 | Stopped the task, deleted the cluster, deregistered the task definition, deleted the security group | A cluster with running tasks cannot be deleted, so the order matters |
| 8 | Published the project as a GitHub repo with README, Dockerfile, app.py, requirements.txt and a screenshot | Anyone can read and rebuild it |

## Breaks and wrong guesses
| What I thought | What is true | Why |
|---|---|---|
| ECS and Fargate are the same thing | ECS is the manager that runs containers, Fargate is the AWS-managed compute it runs them on | ECS can also run on EC2 servers you manage |
| ECR and Docker are containers | ECR is a registry (storage), Docker is the tool, a container is a running image | Different jobs: store, build, run |
| The security group belongs on ECR | It is set on the running task | Only a running thing has a network interface to protect |
| Port 5000 matches the web user | The container port matches the port the app listens on (gunicorn --bind 0.0.0.0:5000) | The app is what listens |
| Pricing types blurred together (Spot, Savings Plan, Capacity Reservation) | Spot = can be interrupted, Savings Plan = steady and flexible, Capacity Reservation = holds capacity only | Trigger words in the exam question |
| Budget alerts work once created | The email recipient must be verified | Status showed Inactive |
| Region error was a permissions bug | An SCP explicitly denied N. Virginia, Ohio was allowed | An explicit deny beats any IAM allow |
| Cluster delete would stop the task for me | ECS refuses to delete a cluster that still has running tasks | Built-in safety rule |

## What I learned
- ECS runs the container, Fargate supplies the machine, ECR only stores the image
- A task definition is a saved blueprint, a task is a running copy, and revisions cannot be edited, only replaced
- Cost Explorer = where the money went, Budgets = warn me, Trusted Advisor = what is wasteful or unsafe, Compute Optimizer = is it the right size
- Always check the console region first when you get "access denied"

## Check yourself
- Which service stores the image and which one runs it?
- Why can a security group not be deleted while a task still uses it?
- A job can be restarted if interrupted: which EC2 pricing type?
