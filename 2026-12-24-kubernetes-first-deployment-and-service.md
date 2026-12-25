# 2026-12-24: Kubernetes basics, first Deployment and Service

## What I did
- Learned why Kubernetes exists: Docker runs a container, Kubernetes manages many containers (self-healing, scaling, rolling updates).
- Tried to build a practice cluster with kind in AWS CloudShell. It failed because CloudShell's Docker cannot boot the node (it lacks the powers kind needs). Switched to Docker Desktop's built-in Kubernetes (kubeadm, 1 node) on my Mac.
- Created a Deployment of 3 nginx Pods, deleted one Pod on purpose and watched a new one appear with a new name.
- Exposed the Deployment with a Service (port 8080 to container port 80) and reached it with `curl http://localhost:8080`.

## Words
| Word | Plain meaning |
|---|---|
| Pod | The smallest thing Kubernetes runs: a box around a container |
| Deployment | Keeps N copies of a Pod running, replaces any that die |
| ReplicaSet | The helper that counts the Pods (part of the Pod name) |
| Service | One stable address in front of Pods, sends traffic only to live ones |
| Node | One server in the cluster |
| kubectl | The command-line remote control for a cluster |
| kind | Builds a practice cluster inside Docker containers |

## Commands
| Command | What it does |
|---|---|
| `kubectl get nodes` | Lists the servers in the cluster |
| `kubectl create deployment web --image=nginx:1.27 --replicas=3` | Creates a Deployment with 3 Pods |
| `kubectl get pods` | Lists Pods |
| `kubectl delete pod NAME` | Deletes one Pod (the Deployment replaces it) |
| `kubectl expose deployment web --port=8080 --target-port=80 --type=LoadBalancer` | Creates a Service in front of the Deployment |

## Lessons
- Pod names and addresses change, so callers use a Service.
- `--port` is the Service's port, `--target-port` is the port inside the container (like Docker `-p outside:inside`).
- When a tool fails in one environment, read the error, find the real limit, and switch environments instead of retrying.
- `curl -L` follows redirects, `-o` names the output file.
