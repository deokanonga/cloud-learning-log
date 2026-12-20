# Secrets Manager, latency routing and VPC peering (2026-12-19)

## The problem
Three things I could pick from a list on an exam but had never built: where passwords live so they are never in code, how DNS can send each user to the fastest Region, and what it really takes to connect two VPCs.

## What I built (all deleted the same day)

| Lab | What I created | What I saw |
|---|---|---|
| Secrets Manager | A secret with fake credentials, read from CloudShell | The value came back decrypted, "Last retrieved" got a date, and after deleting it the same command returned ResourceNotFoundException |
| Route 53 latency routing | Two latency records for one name (Ohio and Ireland) with fake documentation IPs | The Test record tool returned Ohio for the default simulated user and Ireland when I simulated a user in a UK network |
| VPC peering | Two VPCs with different ranges, a peering connection, routes on both sides | Peering was Active but had no routes until I added them; a third VPC with an overlapping range was refused |

## Steps
1. Secrets Manager: store a secret ("Other type of secret"), keep the default AWS managed key, leave rotation off, read it with `aws secretsmanager get-secret-value`, delete it with `--force-delete-without-recovery`.
2. Route 53: create two records with the same name and the Latency routing policy, one per Region, then use Test record (with and without an EDNS0 client subnet).
3. VPC: create the VPCs (10.10.0.0/16 and 10.20.0.0/16), create the peering connection, accept it, check the route tables, add a route to the other VPC's range on both sides.
4. Delete in order: peering connection (with its routes), then the VPCs.

## Breaks and wrong guesses

| What happened | What I learned |
|---|---|
| I thought "IGW is missing" was why peered VPCs could not talk | Peering traffic never uses an internet gateway. What is missing is the route in each route table (and the security group rules) |
| Peering showed Pending acceptance first | It is a request; the other side must accept before it is Active |
| Test A returned Ohio and I thought it used my real location | The Test record tool is a simulation. With no resolver given it pretends the resolver is in US East |
| Peering two VPCs with the same range | AWS refuses it right in the form: overlapping CIDRs cannot be peered |
| I mixed up a launch template and Image Builder again, and nested stacks vs StackSets | Image Builder builds the image. StackSets deploy one template to many accounts and Regions |

## What I learned
- Rotation means changing a password on a schedule, so a leaked one stops working. A Lambda does the change, and the app asks Secrets Manager for the current value instead of keeping a hardcoded one.
- Latency routing uses measured network delay, not the country. Geolocation uses the country.
- The resolver is the DNS middleman. The EDNS0 client subnet is a hint about where the real user is.
- Peering needs: non-overlapping CIDRs, acceptance, routes on both sides, security group rules. It is not transitive.
- CIDR = Classless Inter-Domain Routing. A smaller number after the slash means a bigger range.

## Check yourself
1. A peering connection is Active but two instances cannot reach each other. What two things do you check?
2. Which routing policy sends each user to the Region with the lowest delay?
3. Why is a secret better than a password in the code?
