# Cloud Learning Log

Daily hands-on AWS and DevOps labs. Every day follows the same loop:

1. **Problem**: a real scenario to solve
2. **Build**: in my own AWS account
3. **Break it on purpose**: then fix it from the error messages
4. **Explain**: what I can now explain without notes

## Log

| Date | Topic | Highlights |
|---|---|---|
| 2026-10-26 | [VPC fundamentals](2026-10-26-vpc-day-1.md) | Custom VPC 10.0.0.0/16, route tables vs security groups, 3 protected defaults |
| 2026-10-27 | [Subnets in two AZs](2026-10-27-vpc-day-2.md) | 4 subnets across 2 AZs, CIDR math, overlap and out-of-range breaks |
| 2026-10-28 | [Route tables and the internet gateway](2026-10-28-vpc-day-3.md) | Public route table, IGW, longest prefix match, removed 0.0.0.0/0 on purpose |
| 2026-10-29 | [NAT gateway and private subnets](2026-10-29-vpc-day-4.md) | NAT in public subnet, packet path, IGW vs NAT, deleted same day (~3 cents) |
| 2026-10-30 | [Security groups vs network ACLs](2026-10-30-vpc-day-5.md) | web-sg (80/443, no SSH), stateful vs stateless, ephemeral ports, broken NACL built for next week |
| 2026-11-03 | [CloudWatch + CloudTrail](2026-11-03-cloudwatch-cloudtrail.md) | Found a real bug via 0 Lambda invocations; tested an alarm to SNS email; built a dashboard; traced a deploy and a security group change in CloudTrail; created a trail to S3 |
| 2026-11-04 | [AWS Config](2026-11-04-aws-config.md) | Recorded security groups; restricted-ssh rule caught SSH open to 0.0.0.0/0 (Noncompliant), fixed it back to Compliant; read the resource timeline and JSON diff; detective vs preventive controls |
| 2026-11-05 | [Project 3: EC2 web server](2026-11-05-project-3-ec2-web-server.md) | EC2 in deo-lab-vpc with user data, Session Manager (no SSH/keys), CPU alarm to SNS triggered for real, broke and fixed a NACL (port 80 + 1024–65535 reply ports) |
| 2026-11-09 | [S3 versioning + lifecycle](2026-11-09-s3-versioning.md) | Versioned bucket, recovered a deleted file by removing its delete marker, lifecycle rule for noncurrent versions (30 days), broke it by suspending versioning (null version overwrote version 1) |
| 2026-11-10 | [S3 storage classes + encryption](2026-11-10-s3-storage-classes-encryption.md) | Uploaded objects to Standard-IA and Glacier, lifecycle transitions (30/90/365 days), restored an archived object, lifecycle vs Intelligent-Tiering, SSE-S3 vs SSE-KMS |
| 2026-11-11 | [DynamoDB PITR + deletion protection](2026-11-11-dynamodb-pitr-restore.md) | Enabled point-in-time recovery on the live Inquiries table, deleted a test record and recovered it via restore to a new table, copied it back, enabled deletion protection |
| 2026-11-12 | [AWS Backup + backup plans](2026-11-12-aws-backup.md) | Vault, daily plan with 35 day retention, assigned the Inquiries table, ran an on-demand backup and restored it to a new table (10 items, no PITR or deletion protection), PITR vs backup plan |
| 2026-11-13 | [Gallery v1: private bucket + presigned URLs](2026-11-13-gallery-v1-presigned-urls.md) | Private bucket with Block Public Access, presigned link opened a photo in incognito and expired after 15 min, read AccessDenied variants, lifecycle to Deep Archive for originals |
| 2026-11-16 | [IAM review: least-privilege role for the gallery](2026-11-16-iam-least-privilege-role.md) | Policy with GetObject on one folder, role trusted by Lambda, tested in the Policy Simulator (allowed, implicit deny), trust vs permissions policy, SCPs as a ceiling |
| 2026-11-17 | [Networking review: 3 breaks on purpose](2026-11-17-networking-review.md) | NACL deny order, stateless reply rule, deleting the IGW route turns a public subnet private |
| 2026-11-18 | [Monitoring and auditing review: CloudTrail hunt, alarms, Config](2026-11-18-monitoring-auditing-review.md) | Who deleted the route, Insufficient data alarms, Config history only while recording |
| 2026-11-19 | [Storage and resilience: recover a file from an EBS snapshot](2026-11-19-storage-resilience-ebs-recovery.md) | S3 vs EBS vs EFS, snapshot restore, duplicate UUID mount error |
| 2026-11-20 | [Practice assessment and SSH opened alert](2026-11-20-practice-assessment-ssh-alert.md) | Timed set 10/12, EventBridge rule + SNS email when SSH opens, why delete does not alert |
| 2026-11-21 | [Domain transfer to Route 53 and DNS move](2026-11-21-domain-transfer-route53-dns.md) | Registrar vs DNS, compared both zones, name servers to AWS, Cognito allow-lists |
| 2026-11-23 | [Readiness assessment, practice test 2](2026-11-23-readiness-assessment.md) | Timed set 9/12 (75%), IAM and CloudTrail gaps, exam date decided by test 3 |
| 2026-11-24 | [IAM lab: trust vs permissions, explicit deny](2026-11-24-iam-trust-vs-permissions-lab.md) | Assumed a role from the CLI, wrong trust policy blocks AssumeRole, explicit Deny beats Allow, reading the two deny error sentences |
| 2026-11-25 | [Config rules and CloudTrail fields](2026-11-25-config-rules-cloudtrail-fields.md) | Versioning rule on S3 buckets, Noncompliant to Compliant, Config before/after diff, PutBucketVersioning event and userIdentity session name |
| 2026-11-30 | [Route 53 weighted routing and DNS basics](2026-11-30-route53-weighted-routing.md) | Weighted records 90/10, dig loop (19 to 1), record vs hosted zone vs name server, NS vs A |
| 2026-12-01 | [Docker 1: images, containers and ports](2026-12-01-docker-1-images-and-containers.md) | Installed Docker, ran containers from the hello-world and nginx images, port mapping and port clash, foreground vs -d, pull vs run, cleanup |
| 2026-12-02 | [Docker 2: my first Dockerfile and image](2026-12-02-docker-2-dockerfile-and-first-image.md) | Wrote a Flask app, a Dockerfile and built my first image, broke it (frozen image, wrong port), echo/wc/man |
| 2026-12-03 | [CloudFormation: first stack and rollback](2026-12-03-cloudformation-stack-and-rollback.md) | Wrote a template, built a stack, broke it with a bad update and watched the rollback |
| 2026-12-04 | [Drift detection, exam booked, Python check](2026-12-04-drift-detection-exam-booking-python-check.md) | Detected drift on my stack, deleted it cleanly, booked the CloudOps exam for Dec 8 |
| 2026-12-09 | [CloudOps exam: first attempt and retake plan](2026-12-09-first-exam-attempt-and-retake-plan.md) | Did not pass the first attempt, read the score report, planned a retake for Dec 22 |
| 2026-12-14 | [Docker image cache, non-root container, gunicorn](2026-12-14-docker-cache-non-root-and-exam-quizzes.md) | Fixed slow rebuilds with layer order, ran the container as a normal user, switched to gunicorn, scored 8/10 on two exam domains |
| 2026-12-15 | [Push a Docker image to ECR and look inside it](2026-12-15-ecr-push-and-inside-the-image.md) | Created an ECR repository, pushed and pulled my image from CloudShell, opened the image to see its files, scored 4/10 on a cost quiz |
| 2026-12-16 | [Run my container on ECS Fargate and explore the AWS cost tools](2026-12-16-ecs-fargate-and-cost-tools.md) | Ran my ECR image on Fargate, tested it from the internet, deleted everything the same day, retook the cost quiz 4/10 to 8/10 |
| 2026-12-17 | [Auto Scaling and a load balancer: self-healing, rolling updates and a broken template](2026-12-17-asg-alb-lab-self-healing-and-rolling-refresh.md) | Built launch template, target group, ALB and Auto Scaling group, killed a server and watched it heal, ran a rolling instance refresh, debugged a broken template version, deleted everything the same day |
| 2026-12-19 | [Secrets Manager, latency routing and VPC peering](2026-12-19-secrets-manager-latency-routing-and-vpc-peering.md) | Stored and read a secret from CloudShell, tested latency routing with the Route 53 Test record tool, built a VPC peering with routes on both sides, saw AWS refuse overlapping ranges, deleted everything the same day |
| 2026-12-20 | [CloudFormation change sets and replacement](2026-12-20-cloudformation-change-sets-and-replacement.md) | Built an SNS topic stack, previewed two updates with change sets (label change = Replacement False, name change = Replacement True), read the JSON, deleted the stack the same day |
| 2026-12-21 | [Disaster recovery, StackSets and mock exam 2](2026-12-21-disaster-recovery-stacksets-and-mock-2.md) | Compared the 4 disaster recovery strategies, a snapshot copy to another Region was blocked by an organization policy, and scored 86% on a timed 65-question mock |
| 2026-12-24 | [Kubernetes first Deployment and Service](2026-12-24-kubernetes-first-deployment-and-service.md) | Built a 3-Pod Deployment on Docker Desktop's Kubernetes, deleted a Pod and watched it self-heal, exposed it with a Service and reached it with curl; kind failed in CloudShell, so switched environments |
| 2026-12-25 | [Kubernetes ConfigMap, Secret and health probes](2026-12-25-kubernetes-configmap-secret-and-probes.md) | Fed settings and a password into Pods from a ConfigMap and Secret, saw why a restart is needed to pick up changes, then broke a liveness probe on purpose, read CrashLoopBackOff in the Pod events, and fixed it with a rolling update |
| 2026-12-26 | [Kubernetes scaling, rolling updates and rollback](2026-12-26-kubernetes-scaling-rollouts-and-rollback.md) | Scaled a Deployment by hand and through the file, ran a rolling update, broke it with a bad image tag while the old Pods kept the app up, read the cause in the Pod events, and rolled back |
| 2026-12-28 | [Kubernetes Project 1: inquiry API and Service ports](2026-12-28-kubernetes-project-1-inquiry-api-and-service-ports.md) | Built a small API image, ran it on Kubernetes behind a Service, killed a Pod and watched it come back, then broke the Service port and found the cause in the Endpoints |
| 2026-12-30 | [Kubernetes Projects 2 and 3: config, probes, rolling update, scaling and rollback](2026-12-30-kubernetes-projects-2-and-3-config-probes-scaling-and-rollback.md) | Moved settings into a ConfigMap, added health probes, rolled out a new image with zero failed calls, scaled to 4, then broke a rollout on purpose, found the cause in the Events and rolled back |

## Projects built along the way
- [Serverless Photography Website](https://github.com/deokanonga/serverless-photography-website)
- [Serverless Client Tracker](https://github.com/deokanonga/serverless-client-tracker)
- [EC2 Web Server Lab](https://github.com/deokanonga/ec2-web-server-lab)
- [Containerized Flask App on ECR and Fargate](https://github.com/deokanonga/containerized-flask-ecr-fargate)

