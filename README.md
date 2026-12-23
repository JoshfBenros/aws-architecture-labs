# AWS Architecture Labs

I use this repository to work through AWS design questions as I study for the Solutions Architect – Associate exam. Each design follows a request through a system. Each lab starts with a prediction I can test.

## Architecture designs

| Design | Question | Status |
| --- | --- | --- |
| [001 · University IT ticketing](designs/001-university-ticketing/README.md) | Can students submit tickets while one zone is down or email delivery is delayed? | Concept only |

[Web tier](designs/001-university-ticketing/diagrams/01-web-tier.png) · [Ticket events](designs/001-university-ticketing/diagrams/02-ticket-events.png) · [Zone failure](designs/001-university-ticketing/diagrams/03-zone-failure.png)

![Request path from a browser to a load balancer, private EC2 instances and a Multi-AZ database](designs/001-university-ticketing/diagrams/01-web-tier.png)

## Hands-on labs

| Lab | Question | Status |
| --- | --- | --- |
| [001 · S3 and Lambda](labs/001-s3-lambda-csv/README.md) | Can Lambda save a report in its input bucket without starting another run? | Test plan only |

## Completed projects

| Project | What I tested | Status |
| --- | --- | --- |
| [AWS Time Service](https://github.com/JoshfBenros/aws-time-service) | I terminated one EC2 instance and checked whether the site stayed available while Auto Scaling replaced it. | Deployed, tested and taken down |

The [ticketing design](designs/001-university-ticketing/README.md#3-what-if-zone-a-fails) takes that test a step further by considering an entire Availability Zone outage.
