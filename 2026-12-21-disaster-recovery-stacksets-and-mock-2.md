# 2026-12-21: Disaster recovery strategies, StackSets vs nested stacks, and mock exam 2

## What I did
- Compared nested stacks and StackSets with a table, then answered a scenario correctly (one Config rule in many accounts and Regions = StackSets).
- Learned the four disaster recovery strategies and picked warm standby for a scenario with a recovery time of minutes.
- Built an EBS volume and a snapshot, then tried to copy the snapshot to another Region.
- Took a timed 65-question scenario mock exam.

## Disaster recovery ladder
| Strategy | What runs in the second Region | Recovery time | Cost |
|---|---|---|---|
| Backup and restore | Nothing, only backups | Hours | Lowest |
| Pilot light | Core pieces only (database), servers off | Tens of minutes | Low |
| Warm standby | A smaller, fully working copy | Minutes | Medium |
| Multi-site active-active | A full copy serving traffic | Near zero | Highest |

RTO = how long the system can be down. RPO = how much data I can afford to lose.

## Snapshot lab
- Created a 1 GiB volume and a snapshot, checked its status with a read-only `describe` command.
- `copy-snapshot` to a second Region failed with UnauthorizedOperation. The cause was an organization policy (SCP) that blocks other Regions. This is a good reminder that an explicit deny from the organization wins over my own permissions.
- Learned that volumes and snapshots exist on their own, without any EC2 instance, and that snapshots belong to one Region until they are copied.
- Deleted the volume and the snapshot the same day.

## Mock exam 2
- 56/65 = 86%, finished in about 66 minutes of 130.
- Misses: EventBridge vs CloudWatch alarm, Synthetics canary, detailed monitoring, Logs subscription filter, deregistration delay, launch template vs launch configuration, Service Catalog, IAM Access Analyzer, VPC Flow Logs.
- Re-quiz on those topics the same evening: 12/12.

## Lessons
- Match the keyword in the question to one service: something happened (EventBridge), a number (alarm), a log line (filter), who did it (CloudTrail).
- A label (like a description) can be changed in place, but changing a name can force replacement.
