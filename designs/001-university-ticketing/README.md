# University IT ticketing on AWS

**Design 001 · Concept only · us-west-2**

A student submits a password reset request between classes. The portal should return a ticket number even if email delivery is delayed. What happens if an entire Availability Zone becomes unavailable?

This exercise covers the web tier, ticket creation and asynchronous processing. Authentication and the password reset itself are outside its scope. The database standby and transactional outbox are proposed extensions to the original exercise. No resources were deployed or failure tests run for this design.

## 1. How a request reaches the application

![Route 53, a public ALB, four private EC2 instances and an RDS primary and standby across two zones](diagrams/01-web-tier.png)

[Edit the diagram in draw.io](diagrams/01-web-tier.drawio)

1. **Resolve the name.** A Route 53 alias points the portal name to the Application Load Balancer (ALB). The browser then connects to the ALB. DNS is separate from the web request.
2. **Redirect or accept.** The HTTP listener on port 80 returns a redirect. A browser already using HTTPS connects directly to port 443. The ALB presents the AWS Certificate Manager (ACM) certificate issued in us-west-2 and terminates TLS.
3. **Forward to the app.** The ALB selects a healthy registered target and opens a separate connection on HTTP 8080. The target group defines the backends and health checks. The single Auto Scaling group maintains the instance count across both zones.
4. **Store the ticket.** The app uses the RDS endpoint. In this proposed Multi-AZ DB instance deployment, a standby in the other zone receives a synchronous copy for failover.

| Destination | Inbound source | Port and purpose |
| --- | --- | --- |
| ALB | Internet, IPv4 | TCP 80 redirect and TCP 443 HTTPS |
| App instances | ALB security group | TCP 8080 for application traffic and health checks |
| Database | App security group | Database engine port only |

**Trade-off.** The browser connection is encrypted. The internal HTTP hop is plaintext. An encryption-in-transit requirement for that hop would call for HTTPS targets and TLS on the instances. Restricting access with a security group does not encrypt that traffic.

## 2. How one ticket starts three jobs

![A ticket and event are recorded together before an event publisher sends the event to SNS and three SQS queues](diagrams/02-ticket-events.png)

[Edit the diagram in draw.io](diagrams/02-ticket-events.drawio)

**The risk.** Suppose the application saves a ticket, then crashes before sending its notification. A student could have a valid ticket that nobody hears about.

**Proposed extension.** Save the ticket and a pending event in the same RDS transaction. Return the ticket number after commit. A publisher in the application tier reads pending events, publishes each event to SNS, and marks it sent after acknowledgement. This is the transactional outbox pattern. The added work is running the publisher and monitoring its backlog.

Each subscriber has its own SQS queue. A delay in student confirmations can build a backlog there while IT alerts and classification continue. If the confirmation function fails, its message becomes available for retry after the SQS visibility timeout. The handler should check a stable event ID to avoid sending a second confirmation. Pass a ticket reference and keep sensitive request details out of messages.

This view shows logical event flow. The private application tier would need a path to the SNS and SQS APIs, such as interface VPC endpoints, plus appropriate IAM permissions. Email delivery services and endpoint networking are omitted.

## 3. What if Zone A fails?

![Three stages showing four targets, two surviving targets and a possible return to four in Zone B](diagrams/03-zone-failure.png)

[Edit the diagram in draw.io](diagrams/03-zone-failure.drawio)

| Stage | Healthy targets in A | Healthy targets in B | Desired total |
| --- | ---: | ---: | ---: |
| Normal | 2 | 2 | 4 |
| A unavailable | 0 | 2 | 4 |
| Possible recovery | 0 | 4 | 4 |

The minimum of 2, desired capacity of 4 and maximum of 8 apply to the **whole group**. Assume ELB health checks are enabled for Auto Scaling. Once the affected targets fail checks, the ALB routes to healthy targets in B. Auto Scaling can seek replacement capacity there. Four healthy targets in B is one possible outcome, subject to available capacity and startup time.

**What could still go wrong?** The remaining pair may be overloaded. If the RDS primary was in A, database failover can briefly interrupt writes. The app must reconnect to the database endpoint and handle retries safely. A healthy web tier alone does not prove ticket submissions will succeed.

**How I would test it.** Before simulating a zone outage, measure the request rate that two instances can sustain. During the test, compare target health, successful ticket writes, request latency and queue age. Verify that a repeated submission produces a single ticket. This is a proposed test plan.

## AWS references

- [Architecture icons](https://aws.amazon.com/architecture/icons/) · [ALB listeners](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-listeners.html) · [ALB security groups](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-update-security-groups.html)
- [EC2 Auto Scaling across zones](https://docs.aws.amazon.com/autoscaling/ec2/userguide/auto-scaling-benefits.html) · [Health checks](https://docs.aws.amazon.com/autoscaling/ec2/userguide/health-checks-overview.html) · [RDS standby](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZSingleStandby.html)
- [SNS and SQS fan-out](https://docs.aws.amazon.com/sns/latest/dg/sns-sqs-as-subscriber.html) · [Transactional outbox](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html)
