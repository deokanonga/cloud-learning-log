# Auto Scaling and a load balancer: self-healing, rolling updates and a broken template

## The problem
One server is a single point of failure: if it dies at 3 AM nobody replaces it, and updating it means downtime. I needed a web tier that keeps itself alive across two Availability Zones, spreads traffic, and can be updated without taking the site down. I had never built this by hand (the load balancer, target group and launch template were only definitions), and the night before I scored 59/65 (91%) on a timed 65-question mock exam, with my misses in exactly these topics.

## What I built
| Piece | Setting |
|---|---|
| Launch template `lab-template` | Amazon Linux 2023, t3.micro, security group allowing HTTP 80, user data script that installs Apache and writes a page showing the server's own name and zone |
| Target group | Instance targets, HTTP 80, health check path `/`, no servers registered by hand |
| Application Load Balancer | Internet-facing, 2 Availability Zones, HTTP 80 listener forwarding to the target group |
| Auto Scaling group | Template default version, 2 subnets in 2 zones, desired 2 / min 2 / max 4, ELB health checks on, grace period 300 s |
| Test 1 | Refreshing the load balancer address alternated between the two zones |
| Test 2 | Terminated one server: the site stayed up and the group launched a replacement by itself |
| Test 3 | Instance refresh (terminate and launch, min healthy 50%, warmup 120 s) to roll out a new template version |
| Cleanup | Deleted in order: Auto Scaling group, load balancer, target group, launch template, security group |

## Steps
| Step | What I did | Why |
|---|---|---|
| 1 | Drew the map before building | Each piece depends on the one before it |
| 2 | Created the launch template with a user data script | The ASG starts servers with nobody at the keyboard, so it needs a saved recipe |
| 3 | Created the target group with no targets | The ASG registers and removes servers by itself |
| 4 | Created the load balancer with a listener forwarding to the target group | A listener needs an existing target group |
| 5 | Created the Auto Scaling group with ELB health checks on | Otherwise it only replaces servers that are stopped, not servers whose web app is dead |
| 6 | Watched servers go from initial to healthy | The health check has to wait for the startup script |
| 7 | Killed one server and watched the activity log | Proof that the group restores desired capacity |
| 8 | Made template version 2 and set it as default, then ran an instance refresh | Running servers never re-run user data, so they must be replaced |
| 9 | Deleted everything in reverse order | A target group cannot be deleted while a load balancer points to it |

## Breaks and wrong guesses
| What I thought | What is true | Why |
|---|---|---|
| The target group only checks health | It holds the list of servers, the port, and the health check | It is the roster with a fitness test |
| The load balancer sends to the least busy server | By default it shares requests in turn (round robin) among healthy targets | Least busy is an optional setting |
| Servers appear when a request arrives | The group keeps its desired count at all times, scaling policies only change that number | A metric crossing a threshold triggers scaling, not the request itself |
| The first refresh got stuck at 33% | My version 2 script was missing the last line that starts Apache | Port 80 was open but nothing was listening, so every new server failed its health check and the refresh waited |
| Version 2 of the page and version 2 of the template are the same | The page label and the template version are separate things | I fixed it as template version 3, which still printed "v2" |
| 100% minimum healthy means all servers are down | It means 100% must stay healthy | Higher number means safer: min 50% replaces half at a time |
| Attaching a server to a group of 2 keeps desired at 2 | Desired goes up by 1 | Attach adds capacity |
| Users should browse to a server's IP | They use a stable name, the server IP changes with every replacement | The load balancer name stays the same |

## What I learned
- The Auto Scaling group keeps N servers alive, the target group says who is healthy, the load balancer sends traffic only to healthy ones, the launch template is the recipe
- A bad template version did not take the site down: the rolling refresh stalled and the old server kept serving
- Healthy means answering, not up to date: only an instance refresh gets a new template version onto existing servers
- ELB health checks in the group make it replace servers that fail the load balancer check, and the grace period stops it replacing servers that are still booting
- Load balancer types: ALB for HTTP and routing, NLB for UDP, static IP and speed, GWLB for security appliances
- VPC peering: point to point, no transit, no overlapping ranges, routes on both sides
- A member account in an AWS Organization cannot change billing, the management account pays the bill and holds the root user

## Check yourself
- A new server keeps failing the load balancer check right after launch: what do you look at first?
- Which setting keeps 100% of capacity during an instance refresh, and what does it cost?
- A game needs UDP and a fixed IP address: which load balancer type?
