# EC2 monitoring and logging

[All labs](../../README.md#hands-on-labs) · **Lab 002** · Hands-on · Alarm and log delivery checks pending

A browser timeout tells me very little about what went wrong. I wanted to see how I could tell a stopped web server from a network problem or a recent configuration change.

I combined notes from two EC2 exercises here. In the first, I set up Apache and tested browser access. In the second, I built a custom VPC and monitored a separate instance. The diagrams show how the pieces fit together across both exercises.

## 1. Reaching the web server

![A browser reaches Apache on port 80. Only the administrator’s IPv4 address can use port 22 through the EC2 security group.](diagrams/01-web-access.png)

[Edit this diagram in draw.io](diagrams/01-web-access.drawio)

I ran Apache on an Amazon Linux 2023 `t3.micro` instance. For the browser test, I allowed HTTP on port 80 from any IPv4 address. I restricted SSH on port 22 to my own IPv4 address and used a key to sign in.

I checked that [Apache was running](screenshots/apache-status.png) and loaded the default page in a browser. In the monitoring exercise, I associated the public subnet with a route table that sent the default IPv4 route to an internet gateway. I also tested the page locally with `curl localhost`.

**Troubleshooting order.** If the local request fails, check the service and listening port first. If it works but the browser times out, check the public address, route and inbound rule. A successful local request only tests the server itself.

## 2. Finding the right signal

![The EC2 agent publishes CPU metrics to CloudWatch. VPC Flow Logs targets CloudWatch Logs. CloudTrail targets an S3 bucket.](diagrams/02-monitoring-paths.png)

[Edit this diagram in draw.io](diagrams/02-monitoring-paths.drawio)

I attached an instance role with `CloudWatchAgentServerPolicy` and configured the CloudWatch agent. The graph separates CPU time spent in user mode, system mode and idle. The alarm focuses on CPU time spent in user mode. It cannot tell me which process consumed that time.

![CloudWatch graph showing the three CPU measurements](screenshots/cpu-metrics.png)

| Signal | What I captured | What I would verify next |
| --- | --- | --- |
| CPU alarm | The [alarm preview](screenshots/alarm-preview.png) shows a five-minute average of `cpu_usage_user` above 70% as the threshold. | Check alarm history for a transition to `ALARM` and a return to `OK`. |
| Network traffic | The [active flow log](screenshots/flow-log.png) selects all traffic and targets CloudWatch Logs. | Match a known request to a record by time, port and action. Check the delivery role if records are missing. |
| API activity | The [multi-Region trail](screenshots/trail-status.png) shows logging enabled. The last delivery field is blank. | Find a management event in a delivered S3 log file and compare its time with the change. |

**What I learned.** An accepted flow can still end in an HTTP error. I would use the flow record to check network access, then use Apache logs to investigate the response. If the timing lines up with an infrastructure change, I would check CloudTrail for the API call and caller.

## Cleanup checklist

For a repeat run, stop log delivery and remove lab-only alarms, log groups and trails. Terminate the test instance and check for leftover volumes and public IPv4 allocations. After saving the evidence, remove the lab bucket, networking and roles. Check billing for residual charges.

The screenshots are cropped extracts from the original exercises. Solid masks hide resource identifiers. Cleanup and end-to-end delivery were not verified during this review.

[AWS architecture icons](https://aws.amazon.com/architecture/icons/) · [Agent metrics](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/metrics-collected-by-CloudWatch-agent.html) · [Flow Logs](https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs.html) · [CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-create-and-update-a-trail.html)
