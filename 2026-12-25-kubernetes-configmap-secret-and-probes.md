# 2026-12-25: Kubernetes basics, ConfigMap, Secret and health probes

## What I did
- Created a ConfigMap (plain settings) and a Secret (a lab password) and wrote a Deployment in YAML that pulls one value from each into the Pod's environment.
- Checked inside a running Pod with `kubectl exec ... printenv`: only the settings the YAML asked for were there (the third ConfigMap key was not).
- Changed the ConfigMap, saw the running Pods keep the old value, then used a rollout restart to make new Pods pick up the new value.
- Added readiness and liveness probes, then broke the liveness probe on purpose (wrong path). Watched RESTARTS climb and the status turn to CrashLoopBackOff, found the cause in the Pod's Events, fixed the path, and watched the rolling update replace the broken Pods.
- Cleaned up the Deployment, ConfigMap and Secret and confirmed only the default `kubernetes` Service remained.

## Words
| Word | Plain meaning |
|---|---|
| ConfigMap | Plain settings kept outside the app (color, mode) |
| Secret | Passwords and keys. Stored base64, which is encoding, not encryption |
| Environment variable | A named setting the container reads when it starts |
| Readiness probe | "Can you take traffic?" If not, the Pod is taken out of the Service's list |
| Liveness probe | "Are you alive?" If not, the container is restarted |
| CrashLoopBackOff | A container keeps failing and Kubernetes waits longer between restarts |
| kubelet | The agent on each node that starts and restarts containers |
| Rolling update | New Pods start and become ready before old ones are removed |

## Commands
| Command | What it does |
|---|---|
| `kubectl create configmap app-config --from-literal=KEY=value` | Creates a ConfigMap |
| `kubectl create secret generic app-secret --from-literal=KEY=value` | Creates a Secret |
| `kubectl apply -f web.yaml` | Makes the cluster match the file (created, configured or unchanged) |
| `kubectl exec deploy/web -- printenv` | Runs a command inside a Pod of the Deployment |
| `kubectl patch configmap app-config -p '{"data":{"KEY":"new"}}'` | Changes part of an object |
| `kubectl rollout restart deployment web` | Replaces the Pods one by one |
| `kubectl get pods -w` | Watches Pods change live |
| `kubectl describe pod NAME` | Full report, with Events at the bottom |
| `kubectl get rs` | Lists ReplicaSets (old ones stay at 0 for rollback) |
| `kubectl delete -f web.yaml` | Deletes what the file describes |

## Lessons
- A Pod reads its environment variables once, when the container starts. Change a ConfigMap or Secret, then restart the Deployment.
- A ConfigMap key reaches a Pod only if the Deployment asks for it by name.
- A typo in a patch creates a new key instead of failing. Always read the result back.
- Pods are never edited in place. A changed template creates new Pods (new middle part in the name); the age counts from creation.
- Same template again means the Deployment reuses the old ReplicaSet. That is what makes rollback possible.
- Liveness failure: the kubelet restarts the container (same Pod). Readiness failure: no traffic, no restart.
- Troubleshooting order: `get pods`, then `describe` (Events), then `logs`, then fix.
