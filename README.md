# AWS VPC Networking Lab

**Public and private IPv4 routing in Amazon VPC · Europe (London) · AWS Management Console**

I built a single-Availability-Zone VPC with separate public and private subnets, then verified their route table associations and gateway targets in the AWS Console. The design gives a future backend a path to initiate outbound internet connections while keeping internet-initiated connections out of the private subnet through the NAT path.

[Architecture](#architecture) · [Build and business rationale](#build-and-business-rationale) · [Console evidence](#console-evidence) · [Production trade-offs](#production-trade-offs)

## Architecture

```mermaid
flowchart TB
  INTERNET["Internet"]
  subgraph VPC["lab-vpc · 10.0.0.0/16 · eu-west-2"]
    IGW["Internet gateway · lab-igw"]
    subgraph AZ["Availability Zone · eu-west-2a"]
      subgraph PUBLIC["Public subnet · 10.0.25.0/24"]
        NAT["Public zonal NAT gateway"]
      end
      subgraph PRIVATE["Private subnet · 10.0.50.0/24"]
        SOURCE["Private subnet traffic"]
      end
    end
    SOURCE -->|"Private default route · 0.0.0.0/0"| NAT
    NAT -->|"Public default route · 0.0.0.0/0"| IGW
  end
  IGW --> INTERNET
```

Arrows show the configured path for an outbound connection originating in the private subnet. Both route tables also contain the more specific `10.0.0.0/16 → local` route for VPC traffic. The resource map shows a third table because the VPC also has a main route table. The public and private subnets each have an explicit association with their own table.

| Subnet | CIDR | Route table | Local target | Default IPv4 target |
| --- | --- | --- | --- | --- |
| Public | `10.0.25.0/24` | `lab-rtb-public` | `local` | Internet gateway |
| Private | `10.0.50.0/24` | `lab-rtb-private1-eu-west-2a` | `local` | Public NAT gateway in the public subnet |

## Build and business rationale

| Step | Console action | Business reason | Evidence |
| --- | --- | --- | --- |
| 1. Establish the network boundary | In **VPC → Create VPC**, choose **VPC and more**, enable automatic names with the `Lab` prefix, and use `10.0.0.0/16`. | A dedicated address space separates the project from the default VPC. Consistent names make resources easier to identify during reviews and troubleshooting. | [VPC details](screenshots/02-vpc-details.webp) |
| 2. Segment network placement | Select **1 AZ**, **1 public subnet**, and **1 private subnet**. Expand **Customize subnets CIDR blocks** and enter `10.0.25.0/24` and `10.0.50.0/24`. | Separate address ranges support separate routing policies for internet-facing infrastructure and internal workloads. One AZ keeps the training build small. | [Subnet ranges](screenshots/03-subnets.webp) |
| 3. Provision the egress path | Select **Zonal → In 1 AZ** for NAT and **None** for VPC endpoints. Create the VPC and inspect its resource map. | A public NAT gateway provides a managed outbound path for private resources. Leaving endpoints out makes the NAT path straightforward to inspect in this lab. | [Resource map](screenshots/01-resource-map.webp) |
| 4. Verify public routing | Open **Route tables → lab-rtb-public → Routes**. Check the explicit public subnet association and the active default route to the internet gateway. In **Internet gateways**, confirm `lab-igw` is attached to `lab-vpc`. | Verifying both the route and its attachment helps isolate misconfigurations when a public path fails. | [Public routes](screenshots/04-public-route-table.webp) · [Internet gateway](screenshots/07-internet-gateway.webp) |
| 5. Verify private routing | Open **Route tables → lab-rtb-private1-eu-west-2a → Routes**. Check the explicit private subnet association and the active default route to the NAT gateway. | A private application can use this path for outbound calls such as dependency downloads without exposing a direct inbound path through NAT. | [Private routes](screenshots/05-private-route-table.webp) |
| 6. Verify the NAT target | Open **NAT gateways**. Match the gateway ID to the private route and the gateway's subnet ID to the public subnet. Check **Public**, **Zonal**, and **Available**. | Matching IDs across resources confirms the route points to the intended gateway and that the gateway is placed in the subnet with internet routing. | [NAT gateway](screenshots/06-nat-gateway.webp) · [Subnet ranges](screenshots/03-subnets.webp) |

## Console evidence

![AWS VPC resource map showing both subnets, their route tables, and both gateways](screenshots/01-resource-map.webp)

<details>
<summary>View the public and private route tables</summary>

**Public subnet default route → internet gateway**

![Public route table with the active internet gateway and local routes](screenshots/04-public-route-table.webp)

**Private subnet default route → NAT gateway**

![Private route table with the active NAT gateway and local routes](screenshots/05-private-route-table.webp)

</details>

**Validation scope.** This lab verified the configured topology in the console. A follow-on workload test would be needed to establish end-to-end connectivity. The screenshots document routing and gateway configuration. Network ACLs, security group rules, and assessment results are outside the documented evidence.

## Production trade-offs

| Consideration | How I would extend the design |
| --- | --- |
| Availability | Use public and private subnets across at least two AZs. If using zonal NAT gateways, keep private subnet egress in the same AZ as its NAT gateway to reduce cross-AZ dependencies. |
| Security | Use workload-specific security groups based on required flows. A private subnet and a NAT route establish the path, while security groups and network ACLs filter traffic. |
| Cost | Compare NAT gateway processing and hourly charges against the cost and fit of VPC endpoints for supported services. |
| Operations | Define the network in infrastructure as code, add VPC Flow Logs for investigation, and validate egress from a private workload with an explicit test. |

*Lab context: AWS Builder Labs, Introduction to Amazon Virtual Private Cloud. The architecture diagram and write-up were created for this portfolio. Console screenshots are from the lab session, with account details and the NAT public IP masked or cropped where shown.*
