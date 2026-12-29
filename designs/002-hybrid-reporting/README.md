# Hybrid reporting network on AWS

**Design 002 · Concept only · us-west-2**

An internal reporting job runs on a private EC2 instance. It reads files from Amazon S3 and queries a database that still lives in the corporate data center. How can it reach both without a public IP address?

The team wants encrypted database access within a day and wants to keep costs down. I assume the company already has an internet connection and a compatible VPN device. I added software updates and administrator access to show when internet egress is useful. This is a single-zone design exercise. No resources were deployed or connectivity tests run.

## 1. How the VPC router chooses a path

![A private EC2 instance reaches S3 through a gateway endpoint, a corporate database over a VPN and public services through a NAT gateway](diagrams/01-network-routes.png)

[Edit the diagram in draw.io](diagrams/01-network-routes.drawio)

Start at `10.0.2.15` in the private subnet (`10.0.2.0/24`). The application sends traffic to a destination IP. The VPC router checks the route table associated with that subnet and picks the most specific matching route. The **destination** tells it which addresses the route covers. The **target** tells it where to send that traffic next.

| Private subnet destination | Target | What uses it |
| --- | --- | --- |
| `10.0.0.0/16` | Local | Resources inside this VPC |
| AWS-managed S3 prefix list for us-west-2 | S3 gateway endpoint | Report inputs in the same Region |
| `192.168.0.0/16` | Virtual private gateway (VGW) | Corporate database queries |
| `0.0.0.0/0` | Public NAT gateway | Updates and Systems Manager public endpoints |

1. **Read an input file.** The bucket lives in the Region outside the VPC. Associating an S3 gateway endpoint with the private subnet's route table adds the S3 route automatically. It wins over the default route. These reads bypass the NAT and internet gateways, avoiding NAT processing charges. The gateway endpoint has no additional charge.
2. **Query the database.** The address `192.168.10.25` falls inside `192.168.0.0/16`. The router sends that traffic to the VGW. The public subnet plays no part in this query.
3. **Download an update.** A public update server matches the default route. The public NAT gateway sits in `10.0.1.0/24` and has an Elastic IP. That subnet's route table has the VPC's local route and `0.0.0.0/0` pointing to the internet gateway attached to the VPC.

**Who can read the files?** Keep S3 Block Public Access enabled. Give the instance role `s3:GetObject` only on the required input prefix. Assume the job knows the object keys. Limit the endpoint policy to the intended bucket and read operations. Routing provides reachability. IAM and resource policies determine access.

## 2. How a database reply finds EC2

![Two IPsec tunnels connect AWS to the corporate network. The query and reply use the same TCP connection, while a separate SSH attempt is blocked](diagrams/02-database-round-trip.png)

[Edit the diagram in draw.io](diagrams/02-database-round-trip.drawio)

**Why Site-to-Site VPN?** The VPC and corporate address ranges have no overlap. An IPsec VPN can use the existing internet circuit and encrypt traffic between the gateways. Provisioning a new Direct Connect circuit would put the one-day target at risk. The timeline still depends on the corporate network team.

1. **AWS side.** Attach the VGW to the VPC. Create a customer gateway resource in AWS to represent the corporate VPN device. For this static routing design, configure the VPN connection with the corporate prefix `192.168.0.0/16` and add the explicit VGW route shown above.
2. **Corporate side.** Configure both tunnels on the device. Route `10.0.0.0/16` back through the VPN. When the database replies, the destination is now the EC2 private address, `10.0.2.15`.
3. **Connection rules.** For this example, the app uses PostgreSQL over TLS. Allow outbound TCP 5432 from the EC2 security group to `192.168.10.25/32`. Allow that port at the corporate firewall and database only from `10.0.2.15/32` for this job. No NAT changes the source address on this path.

**Why can the reply get in?** EC2 opens the query from a temporary port, shown as 51000. The database replies to that port. The stateful EC2 security group recognizes the connection and allows the reply with no inbound rules. A new SSH connection from the database would be blocked. This example assumes the default network ACL. A restrictive network ACL is stateless and must allow both directions, including the client's return ports.

## 3. How an administrator reaches a private instance

![An authorized operator and the SSM Agent both reach Systems Manager over HTTPS. EC2 also uses NAT for software updates](diagrams/03-private-administration.png)

[Edit the diagram in draw.io](diagrams/03-private-administration.drawio)

Install a current SSM Agent and grant the EC2 role the permissions in `AmazonSSMManagedInstanceCore`. Give operators permission to start sessions only on approved instances using approved session documents. Allow outbound TCP 443 in the EC2 security group for S3, public updates and the agent. The agent connects to regional Systems Manager endpoints, including `ssm` and `ssmmessages`. The operator connects to Session Manager separately. EC2 needs no inbound SSH rule or public IPv4 address.

**Trade-offs.** The NAT gateway and VPN incur charges. The S3 and database paths alone need neither NAT nor an internet gateway in the VPC. Broad outbound HTTPS also allows other HTTPS destinations. A requirement to restrict downloads to approved domains would call for additional filtering. Two VPN tunnels still share one customer device. One instance and one zonal NAT gateway leave the application vulnerable to a zone outage.

**How I would test it.** In a disposable environment, establish a working baseline first. Change one condition at a time and restore it before the next check. Keep a separate way to restore routes if Session Manager becomes unreachable.

| Check | Expected result |
| --- | --- |
| Read a known input object, then one outside the allowed prefix | The first read succeeds and the second returns Access Denied. |
| Query the database, then take one VPN tunnel down | A fresh query succeeds after failover. An open session may need to reconnect. |
| Remove only the private subnet's NAT default route | S3 reads and database queries still work. Public updates and new Session Manager connections fail once the agent loses connectivity. |
| Start a session as an authorized operator with no inbound EC2 rules | The session opens over the agent's outbound channel. A new SSH request from the corporate network remains blocked. |

## AWS references

- [Architecture icons](https://aws.amazon.com/architecture/icons/) · [Gateway endpoint routing](https://docs.aws.amazon.com/vpc/latest/privatelink/gateway-endpoints.html) · [S3 gateway endpoint policies](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html)
- [Site-to-Site VPN components](https://docs.aws.amazon.com/vpn/latest/s2svpn/how_it_works.html) · [VPN routing setup](https://docs.aws.amazon.com/vpn/latest/s2svpn/SetUpVPNConnections.html) · [Security groups](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html)
- [NAT gateways](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html) · [Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html) · [Session Manager prerequisites](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-prerequisites.html)
