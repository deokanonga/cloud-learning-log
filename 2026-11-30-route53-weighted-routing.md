# CloudOps prep: Route 53 weighted routing and DNS basics

## The problem
I knew Route 53 only from the Cloud Practitioner course and had never set up routing policies. CloudOps exam questions ask which policy fits a situation (weighted, failover, geolocation, latency), so I built one for real.

## What I built
| Piece | Setting |
|---|---|
| Hosted zone | deokanonga.com (the folder that holds the records) |
| Record 1 | test, type A, value 192.0.2.1 (documentation IP, no real server), TTL 60, Weighted 90, Record ID old |
| Record 2 | test, type A, value 192.0.2.2, TTL 60, Weighted 10, Record ID new |

## Steps
| Step | What I did | Why |
|---|---|---|
| 1 | Created two records with the same name and different Record IDs | Weighted routing needs several records with one name |
| 2 | `dig +short NS deokanonga.com` | Shows the 4 Route 53 name servers of my zone |
| 3 | `dig +short test.deokanonga.com @<one name server>` three times | Asking the name server directly skips the resolver cache |
| 4 | Loop of 20 lookups piped to `sort \| uniq -c` | Counts how often each answer appears |
| 5 | Result: 19 answers old, 1 answer new | About 90/10, as the weights say |

## Breaks and wrong guesses
| What I thought | What is true | Why |
|---|---|---|
| Weights are percentages that must add up to 100 | Weights are relative: chance = weight / total | 9 and 1 gives the same result as 90 and 10 |
| NS and A records both point to IPs | NS points to name servers, A points to an IPv4 address | NS says who to ask, A is the answer |
| The 4 name servers answer different requests | All 4 hold the same copy, a resolver asks one | Redundancy, spread over .com, .net, .org and .co.uk |
| My loop printed nothing | I had typed dekanonga (missing o), then ns-288awsdns (missing dot) | dig +short prints nothing for a name that does not exist, and an error for a bad server name |

## What I learned
- Record = one line (name to answer). Hosted zone = the folder of records. Name servers = the 4 AWS servers that store a copy of the zone
- Each visitor gets ONE answer; the routing policy decides which record is chosen
- TTL = how long a resolver may cache an answer; a high TTL makes changes slow to appear
- Weighted routing is the tool for shifting a small share of traffic to a new version; weight 0 switches a record off
- Copy and paste commands, and read the error message first

## I can explain
- The difference between a record, a hosted zone and a name server
- Why a weighted lookup returns one IP, not two
- What the weights 90 and 10 mean

## Command ladder, Day 3
mv (rename or move), rm (delete, no trash), cat (show a file). Also used cd - and dig.

## Next
- Failover with a health check, geolocation, then delete the test records
- Tue Dec 1: Docker 1 and a CloudFormation lab
- CloudOps exam moved to Tue Dec 8
