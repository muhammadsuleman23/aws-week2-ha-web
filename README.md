# Highly Available Web Application on AWS

**IT-SIMPLERA Solutions | Cloud Computing AWS | Week 2**
**Student:** Muhammad Suleman | **Date:** 24 December 2026

## Objective
Run a web application on two EC2 instances in separate Availability Zones behind an Application Load Balancer (ALB), and demonstrate health checks and failover.

**Application URL:** http://Week2-ALB-2145765812.us-east-1.elb.amazonaws.com
(available only until lab resources are deleted)

## Architecture
![Architecture](architecture.png)

| Component | Details |
|---|---|
| VPC | Week2-VPC, us-east-1 |
| Public subnets | Week2-Public-A 10.0.1.0/24 (1a), Week2-Public-B 10.0.2.0/24 (1b) |
| Private subnets | Week2-Private-A 10.0.11.0/24 (1a), Week2-Private-B 10.0.12.0/24 (1b) |
| Routing | Week2-Public-RT for public subnets; Week2-Private-RT sends 0.0.0.0/0 to Week2-NAT |
| Load balancer | Week2-ALB, internet-facing, both public subnets |
| Listener | HTTP:80, forwards to Week2-TG (100%), stickiness off |
| Target group | Week2-TG, instance targets, HTTP:80 |
| Instances | Week2-Web-1 (1a), Week2-Web-2 (1b), Amazon Linux 2023, Nginx |
| Administration | SSM Session Manager (Week2-EC2-SSM-Role) |

## Prerequisites
- AWS account with approval for billable resources (ALB, EC2, NAT Gateway)
- Basic Linux and HTTP knowledge
- IAM role with AmazonSSMManagedInstanceCore

## Deployment
1. Create the VPC, two public and two private subnets, Internet Gateway, NAT Gateway and route tables.
2. Create the ALB security group: inbound HTTP 80 from 0.0.0.0/0.
3. Create the EC2 security group: inbound HTTP 80 only from the ALB security group. Do not open SSH.
4. Launch one instance in each private subnet with the SSM role.
5. Connect with Session Manager and install Nginx (use "Server 2" on the second instance):

```
sudo dnf install -y nginx
echo "<h1>Backend Server 1</h1>" | sudo tee /usr/share/nginx/html/index.html
sudo systemctl enable --now nginx
curl http://localhost
```

6. Create Week2-TG (HTTP:80) and register both instances.
7. Create Week2-ALB in both public subnets with an HTTP:80 listener forwarding to Week2-TG.

## Health Check Settings
| Setting | Value |
|---|---|
| Protocol / Path | HTTP, / |
| Port | Traffic port (80) |
| Healthy threshold | 5 consecutive successes |
| Unhealthy threshold | 2 consecutive failures |
| Timeout / Interval | 5 s / 30 s |
| Success codes | 200 |

The ALB sends requests to each target at the set interval. A target that fails 2 checks in a row (about 1 minute) is marked unhealthy and new requests go to healthy targets. It returns after 5 successful checks in a row (about 2.5 minutes).

## Validation and Test Results
```
for i in {1..10}; do curl -s http://Week2-ALB-2145765812.us-east-1.elb.amazonaws.com; done
```

| Test | Result |
|---|---|
| Both targets registered | Healthy |
| 10 requests, normal | Server 1: 4, Server 2: 6 |
| Nginx stopped on Web-1 | Web-1 Unhealthy (Health checks failed) |
| 10 requests during failure | Server 2: 10 |
| After restoring Nginx | Both targets Healthy |

![Traffic distribution](screenshots/01-traffic-distribution.png)
![Nginx stopped on Web-1](screenshots/02-stop-nginx.png)
![Failover: only Server 2](screenshots/03-failover.png)
![Restored: both healthy](screenshots/04-targets-healthy.png)

## Troubleshooting
| Problem | Finding | Resolution |
|---|---|---|
| Session Manager unavailable for Web-1 | Instance was not registered with SSM, although role and NAT route were present | Session Manager connected later |
| Targets unhealthy | nginx.service did not exist and localhost:80 refused connections | Installed and started Nginx on both instances; targets became Healthy |

## Security
- Instances run in private subnets and are managed without SSH.
- The design allows application traffic to instances only from the ALB security group.
- No access keys or passwords are stored in this repository.

## Limitations and Improvements
- A single NAT Gateway in us-east-1a: if that zone fails, Private-B loses outbound internet access.
- HTTP only; HTTPS with an ACM certificate and Auto Scaling are possible improvements.

## Cleanup (after instructor verification)
1. Delete Week2-ALB, then Week2-TG.
2. Terminate both EC2 instances.
3. Delete Week2-NAT, wait until deleted, then release its Elastic IP.
4. Delete security groups, subnets, route tables, Internet Gateway and VPC.
