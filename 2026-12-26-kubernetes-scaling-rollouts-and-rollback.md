# 2026-12-26: Kubernetes basics, scaling, rolling updates and rollback

## What I did
- Created a 2-Pod Deployment from a YAML file (nginx 1.26) on Docker Desktop's Kubernetes.
- Scaled it from 2 to 5 Pods by hand, then applied the original file and watched the cluster go back to 2 (drift: the file is the source of truth). Scaled the right way by changing `replicas` in the file.
- Changed the image to nginx 1.27 and applied it: the Deployment ran a rolling update with a new ReplicaSet, and the old ReplicaSet stayed at 0 for rollback.
- Broke it on purpose with an image tag that does not exist (1.99). The new Pods went `ErrImagePull`, then `ImagePullBackOff`, while the 3 remaining old Pods kept the app up. Read the exact reason in the Pod's Events.
- Rolled back with `kubectl rollout undo`, fixed the file, applied it, and cleaned everything up.
- Side trip: generated a Dockerfile with `docker init` and read it line by line against my Project 4 Dockerfile.
- CloudOps gap block: ElastiCache (Redis vs Memcached, Evictions), reading JSON events (index starts at 0, counting starts at 1), monitoring keywords. 8 of 8 on the quiz.

## Words
| Word | Plain meaning |
|---|---|
| Rollout | Replacing Pods with a new version gradually, so the app stays up |
| ReplicaSet | The object that keeps N identical Pods. A new one is created for each new Pod template |
| maxUnavailable / maxSurge | How many old Pods may be down / how many extra Pods may exist during a rollout (25% each by default) |
| Drift | The cluster no longer matches the file |
| ErrImagePull | The image download just failed |
| ImagePullBackOff | Waiting, with growing delays, before trying the download again |
| Revision | One saved version of a Deployment, used by rollback |

## Commands
| Command | What it does |
|---|---|
| `kubectl scale deployment app --replicas=5` | Changes the number of Pods by hand |
| `kubectl apply -f app.yaml` | Makes the cluster match the file |
| `kubectl rollout status deployment app` | Watches a rollout until it finishes |
| `kubectl rollout history deployment app` | Lists the revisions |
| `kubectl rollout undo deployment app` | Goes back to the previous revision |
| `kubectl get rs` | Lists ReplicaSets |
| `kubectl create deployment demo --image=nginx:1.26 --dry-run=client -o yaml` | Prints a ready YAML file without creating anything |
| `docker init` | Generates a Dockerfile, .dockerignore and compose file for a project |

## Lessons
- If the Pod template changes (image, env, probes), you get a rollout. If only `replicas` changes, you do not.
- `kubectl apply` is what sends the new wish to the cluster. Editing the file alone changes nothing.
- A failed rollout does not take the app down: old Pods keep serving until new ones are Ready. Kubernetes does not undo it for you.
- Troubleshooting order: `get pods`, `describe` (Events), then fix. Undo first if users are affected, then fix the file in Git.
- `rollout undo` does not update the saved copy of the last applied file, so apply the corrected file afterwards.
- Nobody memorizes YAML or Dockerfiles: generate a template, then read and edit it.
