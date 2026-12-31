# 2026-12-30: Kubernetes Projects 2 and 3, config, probes, rolling update, scaling and rollback

## What I did
**Project 2: config and health**
- Moved the app setting `APP_MODE` out of the image into a ConfigMap, and read it in the Deployment with `valueFrom.configMapKeyRef`. One image can now run in many environments.
- Added a readiness probe and a liveness probe on `/health`.
- Changed the ConfigMap from `production` to `staging`: the running Pods kept the old value until `kubectl rollout restart`, because Pods read their environment once at start.
- Broke the readiness probe on purpose (path `/nope`): the new Pods never became Ready, the old Pods kept serving, and the Events showed `Readiness probe failed: HTTP probe failed with statuscode: 404`. Fixed the path and the rollout finished.
- Called the API from inside the cluster with a temporary Pod, using the Service name and the Service port.

**Project 3: scaling and troubleshooting**
- Built image `inquiry-api:v2` that adds the Pod name to every answer. The first build contained a stray `EOF` line: the build passed, but running the image with plain Docker showed `NameError`. Fixed it before any rollout.
- Rolled v1 to v2 with `kubectl apply` while calling the API 8 times in a loop: 8 of 8 answered, no downtime.
- Scaled to 4 Pods and counted which Pod answered 12 calls (uneven, the Service picks randomly), then set `replicas: 4` in the file so the file matches the cluster.
- Broke the Deployment on purpose with a ConfigMap key that does not exist. The new Pods showed `CreateContainerConfigError`, the old Pods kept serving, and the rollout stayed stuck. `kubectl describe pod` showed the cause in the Events: `couldn't find key ... in ConfigMap`.
- Ran `kubectl rollout undo` (it reused the old ReplicaSet), then fixed the typo in the file too, so the next `apply` would not break it again.

## Words
| Word | Plain meaning |
|---|---|
| ConfigMap | Plain, non-secret settings kept outside the image |
| Readiness probe | A check that decides if a Pod gets traffic. Failing means no traffic, no restart |
| Liveness probe | A check that decides if a container is alive. Failing makes the kubelet restart it |
| ReplicaSet | The object that keeps a set number of identical Pods. A new one is created when the Pod template changes |
| Rolling update | Replace Pods a few at a time so the app stays up |
| Rollout undo | Go back to the previous version of the Pod template |
| CreateContainerConfigError | The container could not even be created because its settings are wrong (for example, a missing ConfigMap key) |

## Commands
| Command | What it does |
|---|---|
| `kubectl create configmap inquiry-config --from-literal=APP_MODE=...` | Creates a ConfigMap |
| `kubectl rollout restart deployment inquiry-api` | Restarts the Pods so they read new settings |
| `kubectl rollout status deployment inquiry-api` | Waits for a rollout to finish (`--timeout=20s` stops waiting after 20 seconds) |
| `kubectl rollout history deployment inquiry-api` | Lists saved versions |
| `kubectl rollout undo deployment inquiry-api` | Returns to the previous version |
| `kubectl scale deployment inquiry-api --replicas=4` | Changes the Pod count right now |
| `kubectl get rs` | Lists ReplicaSets |
| `kubectl describe pod NAME \| tail -15` | Shows the last lines of a Pod's details, where the Events are |
| `curl -s -m 2 localhost:8080/` | Calls the API: `-s` silent, `-m 2` max time 2 seconds |
| `... \| grep -o '"pod":"[^"]*"' \| sort \| uniq -c` | Counts how many calls each Pod answered |

## Lessons
- Anything in the Pod template (image, env, probes, ports, labels) changes the ReplicaSet and replaces the Pods. Changing only `replicas` does not create a new ReplicaSet.
- A failing readiness probe or a config error on new Pods does not take the app down: old Pods keep serving until the new ones are Ready.
- `kubectl scale` is temporary. The file is the source of truth: the next `apply` would put the count back.
- A rollback fixes the cluster, not the file. Fix the file too, or the next `apply` breaks it again.
- Diagnose before fixing: `get pods`, then `describe pod`, then read the Events at the bottom.
- Test a new image with plain Docker before rolling it out. A build can pass and the container can still crash at start.
- When a loop prints nothing, remove `-s` to see the error. Silent mode hides errors too.
