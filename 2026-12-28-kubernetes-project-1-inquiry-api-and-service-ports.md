# 2026-12-28: Kubernetes Project 1, an inquiry API behind a Service

## What I did
- Drew the map first: my Mac, a Service, a Deployment with 2 Pods, and the image built from my own code.
- Wrote a small Flask API (`/`, `/health`, and a POST `/inquiry`) and a Dockerfile, then built the image `inquiry-api:v1`. A typo (`app.app` instead of `app:app`) would have built fine and crashed only at start, so I fixed it before running.
- Ran the image with plain Docker first to prove the app works before involving Kubernetes.
- Generated the Deployment and the Service YAML with `--dry-run=client -o yaml` instead of writing them from memory, joined them with `---` in one file, and removed the empty leftover lines.
- Applied the file on Docker Desktop's Kubernetes: 2 Pods Running, Service of type LoadBalancer reachable at `localhost:8080`.
- Deleted one Pod on purpose: the ReplicaSet created a new one and the API kept answering.
- Broke the Service on purpose by changing `targetPort` to a port nothing listens on. Both Pods stayed `Running 1/1`, but curl got `Empty reply from server`. The clue was in the Service's Endpoints (right Pods, wrong port). Fixed it and checked again.

## Words
| Word | Plain meaning |
|---|---|
| Service | One stable address in front of a group of Pods |
| port (Service) | The front door that users call (8080) |
| targetPort | The port inside the Pod the Service forwards to. It must match the port the app listens on (5000) |
| containerPort | The Deployment's note about which port the container uses |
| Endpoints | The list of Pod addresses and ports a Service currently sends traffic to |
| NodePort | An automatic middle port Kubernetes adds for outside access. Not typed by hand |
| Label and selector | How a Service finds its Pods: the selector in the Service matches the label on the Pods |

## Commands
| Command | What it does |
|---|---|
| `docker build -t inquiry-api:v1 .` | Builds the image and names it |
| `docker run --rm -d -p 5001:5000 --name inquiry-test inquiry-api:v1` | Runs the image in the background to test it (Mac port 5001 to container port 5000) |
| `kubectl create deployment ... --dry-run=client -o yaml` | Prints a ready Deployment file without creating anything |
| `kubectl create service loadbalancer inquiry-api --tcp=8080:5000 --dry-run=client -o yaml` | Prints a Service file (8080 for users, 5000 for the Pod) |
| `kubectl apply -f inquiry.yaml` | Creates or updates everything in the file |
| `kubectl get pods,svc` | Lists Pods and Services together (no space after the comma) |
| `kubectl describe svc inquiry-api` | Shows ports and Endpoints of a Service |
| `curl -m 5 localhost:8080/health` | Calls the API and gives up after 5 seconds |

## Lessons
- Kubernetes cannot take over a container started with `docker run`. It starts its own containers from an image through a Deployment.
- Test the image with plain Docker first, so a later problem is known to be in the Kubernetes files, not the app.
- The same port number (5000) appears in three places: where the app listens, `containerPort`, and `targetPort`. They must match.
- Pods `Running 1/1` does not mean users can reach the app. Compare the Service's `TargetPort` and Endpoints with the app's real port.
- Troubleshooting order for "unreachable": curl, `get pods`, `describe svc`, then logs.
- Changing only the Service does not touch the Pods: the Deployment said `unchanged` and no rollout happened.
