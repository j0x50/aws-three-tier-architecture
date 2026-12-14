# Three-Tier Double-AZ Architecture

In this project, I explain how I designed and built a highly available WebApp infrastructure across two Availability Zones using Amazon VPC, EC2, RDS, IAM, SSM, and their associated services.

The objective is to deploy a secure, fault-tolerant infrastructure while understanding how the different AWS services communicate with each other. The result will **NOT** be production-ready, since the AWS Free Tier limits certain functionalities. However, the cloud engineering, networking, and security concepts will be applicable to real-world scenarios and provide valuable hands-on experience.

## Architecture Overview

The infrastructure will be deployed inside a custom VPC across two Availability Zones. The High-Level Design (HLD) diagram will be as follows:

![](imgs/Three_Tier_Architecture.jpg)

### Architecture Components

This project will be AWS-based, so the selected services will come from their platform. However, the same architecture could be implemented in Google Cloud or Azure without issue, provided the engineer follows the appropriate workflow.

| Component | AWS Service / Tool / Concept | Purpose |
|---|---|---|
| Networking | Amazon VPC | Creates an isolated network environment using a Virtual Private Cloud (VPC). |
| Public networking | Public Subnets | Specific subnets will be created with the intention of being exposed to the internet. |
| Private networking | Private Subnets | Specific subnets will be created with the intention of remaining hidden from the internet. |
| Availability | 2 Availability Zones | By using multiple AZs, we can rely on either one in case of an outage, increasing availability. |
| Internet connectivity | Internet Gateway | Allows public subnets to establish bidirectional internet connectivity through their routing tables. |
| Outbound connectivity | NAT Gateways | Allows private subnets to establish outbound internet connectivity without being directly exposed to incoming internet traffic. |
| Load balancing | Application Load Balancer | Distributes incoming traffic across the two instances, reducing the load on individual servers. |
| Application | Amazon EC2 | Provides the virtual machines where the WebApp will be deployed. |
| Auto scaling | Auto Scaling Group | Automatically maintains two EC2 instances across two different AZs. |
| Database | Amazon RDS | Allows us to set up databases using several technologies, with multiple Multi-AZ options for improved reliability. |
| Security | Security Groups | Firewalls operating at the resource level. They determine which traffic is allowed to reach the associated resources. |

### Network Design

For any architecture to work properly, the network must be carefully designed and segmented. The VPC will use the following CIDR range:

`10.0.0.0/22`

I divided it into six subnets distributed across two Availability Zones.

| Subnet | CIDR | Availability Zone | Type |
|---|---|---|---|
| Public-a | 10.0.0.0/25 | AZ A | Public |
| Public-b | 10.0.0.128/25 | AZ B | Public |
| App_Private-a | 10.0.1.0/25 | AZ A | Private |
| App_Private-b | 10.0.1.128/25 | AZ B | Private |
| DB_Private-a | 10.0.2.0/25 | AZ A | Private |
| DB_Private-b | 10.0.2.128/25 | AZ B | Private |

I chose the `/22` CIDR because it provides an address range from `10.0.0.0` to `10.0.3.255`. With a `/23`, the upper end of the range would have been `10.0.1.255`. Since the last subnet ends at `10.0.2.255`, the available address range would have been insufficient.

With the services selected and represented in the diagram, and the network design already defined, we are ready to start building the architecture.

# PHASE 1 — Network Infrastructure

## 1. Creating the VPC

Creating the VPC is the first step, since all the infrastructure will be built around it.

Navigate to:

`AWS Console → VPC → Your VPCs → Create VPC`

Configure:

| Setting | Value |
|---|---|
| Name | WebApp-VPC |
| IPv4 CIDR | 10.0.0.0/22 |
| IPv6 CIDR | No IPv6 CIDR block |
| DNS Resolution | Enabled |
| Tenancy | Default |

DNS resolution is important for this architecture because our EC2 instances will need to resolve domain names when performing operations such as cloning a repository from github.com, downloading Docker images, or connecting to an Amazon RDS database endpoint.

The VPC's DNS resolution setting allows resources inside the VPC to use the Amazon-provided DNS resolver to translate domain names into IP addresses.

This is particularly important when resolving the private DNS endpoint of our RDS database.

DNS resolution only handles name resolution. Internet connectivity for resources in private subnets is provided separately through the NAT Gateways and their associated routing tables.

![VPC creation](imgs/vpc_creation.jpg)

## 2. Create the Subnets

Now, we will create the subnets following the structure we already defined.

Navigate to:

`VPC → Subnets → Create subnet`

Select `WebApp-VPC`.

As an example, we will start with:

**Public-a**

- Name: `Public-a`
- Availability Zone: AZ A
- IPv4 CIDR: `10.0.0.0/25`

![Subnet creation](imgs/subnet_creation.jpg)

Repeat the process for all the following subnets:

### Public Subnets

**Public-a**

- Name: `Public-a`
- Availability Zone: AZ A
- IPv4 CIDR: `10.0.0.0/25`

**Public-b**

- Name: `Public-b`
- Availability Zone: AZ B
- IPv4 CIDR: `10.0.0.128/25`

### Private Application Subnets

**App_Private-a**

- Name: `App_Private-a`
- Availability Zone: AZ A
- IPv4 CIDR: `10.0.1.0/25`

**App_Private-b**

- Name: `App_Private-b`
- Availability Zone: AZ B
- IPv4 CIDR: `10.0.1.128/25`

### Private Database Subnets

**DB_Private-a**

- Name: `DB_Private-a`
- Availability Zone: AZ A
- IPv4 CIDR: `10.0.2.0/25`

**DB_Private-b**

- Name: `DB_Private-b`
- Availability Zone: AZ B
- IPv4 CIDR: `10.0.2.128/25`

After creating all six subnets, verify that their CIDR blocks and Availability Zone assignments are correct.

![All subnets created](imgs/all_subnets_created.jpg)

The Internet Gateway is the component that allows subnets routed through it to communicate with the internet. It allows them to send requests and receive responses, as well as receive incoming requests and respond to them.

Navigate to:

`VPC → Internet Gateways → Create internet gateway`

Configure:

- Name: `WebApp-igw`

Click Create Internet Gateway.

![Internet Gateway creation](imgs/internet_gateway_creation.jpg)

### 3. Attach the Internet Gateway to the VPC

After creating the Internet Gateway (IGW), it must be attached to our VPC so that it can be selected as a target in the routing tables configured in the following sections.

Select `WebApp-igw`.

Choose:

`Actions → Attach to a VPC`

Select:

`WebApp-VPC`

Click Attach Internet Gateway.

![Attach Internet Gateway](imgs/attach_igw_to_VPC.jpg)

The Internet Gateway is now attached to the VPC, but this alone does not provide internet connectivity to the subnets. We must also configure the routing tables.

## 4. Create NAT Gateways

NAT Gateways allow EC2 instances deployed in private subnets to access the internet without exposing them directly to incoming internet traffic. They work similarly to the Internet Gateway in that they allow instances to send requests to the internet and receive responses. However, external internet traffic cannot initiate connections to instances in private subnets through the NAT Gateway.

In my architecture, NAT Gateways are required to allow private application instances to download Docker images, clone a repository from Git, install updates, and access external services.

Navigate to:

`AWS Console → VPC → NAT Gateways → Create NAT Gateway`

### Step 1 — Create NAT Gateways

Configure the following:

| Setting | Value |
|---|---|
| Name | NAT-Gateway-a |
| Subnet | Public-a |
| Connectivity type | Public |
| Elastic IP allocation | Allocate Elastic IP |

Click **Create NAT Gateway**.

Repeat the process for the second Availability Zone:

| Setting | Value |
|---|---|
| Name | NAT-Gateway-b |
| Subnet | Public-b |
| Connectivity type | Public |
| Elastic IP allocation | Allocate Elastic IP |

**Important:** For high availability, we will create one NAT Gateway in each AZ. This allows private application instances to access the internet through the NAT Gateway located in their own AZ.

![](imgs/nat_gateway_creation_example.jpg)

### Step 2 — Verify NAT Gateway Configuration

Navigate to:

`AWS Console → VPC → NAT Gateways`

Verify that both NAT Gateways have the following configuration:

- State: Available
- Connectivity type: Public
- Elastic IP: Associated
- Subnet: Correct public subnet

![](imgs/nat_gateway_state.jpg)

## 5. Create Route Tables

Now that we have configured the gateways required for internet connectivity, we must configure the routing tables. Routing tables determine where network traffic is directed.

Navigate to:

`VPC → Route Tables → Create route table`

Create the following route tables:

| Name | Associated subnets | Purpose |
|---|---|---|
| Public_rtb | Public-a, Public-b | Internet connectivity |
| App_rtb-a | App_Private-a | Private application traffic through NAT Gateway a |
| App_rtb-b | App_Private-b | Private application traffic through NAT Gateway b |
| DB_Private_rtb | DB_Private-a, DB_Private-b | Isolated database networking, with no need for internet connectivity |

For each route table:

- Select `WebApp-VPC`.
- Enter its name.
- Create the route table.

The VPC's local route (`10.0.0.0/22 → local`) is created automatically. This route allows resources within the VPC to communicate with each other through their private IP addresses, regardless of which subnet they belong to, provided the applicable security rules allow the traffic.

![Route table creation](imgs/routing_tables_creation_example.jpg)

## 6. Configure the Routing Tables

Select the routing table you want to configure.

Navigate to:

`Routes → Edit routes → Add route`

The following image shows an example of the public routing table configuration:

![Public route modification](imgs/public_subnet_route_modification.jpg)

Add the following routes to each routing table to ensure proper connectivity:

### Public_rtb

| Destination | Target |
|---|---|
| 10.0.0.0/22 | local |
| 0.0.0.0/0 | WebApp_igw |

### App_rtb-a

| Destination | Target |
|---|---|
| 10.0.0.0/22 | local |
| 0.0.0.0/0 | NAT_Gateway-a |

### App_rtb-b

| Destination | Target |
|---|---|
| 10.0.0.0/22 | local |
| 0.0.0.0/0 | NAT_Gateway-b |

### DB_Private_rtb

| Destination | Target |
|---|---|
| 10.0.0.0/22 | local |

## 7. Associate the Route Tables with Subnets

The routing tables define the rules, but the next step is to associate each table with the appropriate subnets so that those rules are applied to the correct network segments.

Navigate to:

`Route Tables → Subnet associations → Edit subnet associations`

Configure the following associations:

**Public_rtb**

- Public-a
- Public-b

**App_rtb-a**

- App_Private-a

**App_rtb-b**

- App_Private-b

**DB_Private_rtb**

- DB_Private-a
- DB_Private-b

The application and database route tables should contain only their automatically created local route before the additional routes are configured.

![Final route tables](imgs/final_rtbs_state.jpg)

# PHASE 2 — Security Configuration

The network infrastructure is now in place, but traffic between subnets is still relatively unrestricted. In this phase, we will configure the rules that determine what traffic is allowed to enter and leave each component of the infrastructure using Security Groups.

Security Groups act as virtual firewalls for AWS resources. They control inbound and outbound traffic, allowing us to restrict communication between the different components of our infrastructure. They operate at the instance/resource level. If we wanted to configure firewalls at the subnet level, we would use Network ACLs instead. However, for this project, I considered Security Groups to be sufficient.

We will create three Security Groups:

| Security Group | Associated component | Purpose |
|---|---|---|
| ALB_sg | Application Load Balancer | Allow public web traffic |
| APP_sg | EC2 instances | Allow traffic exclusively from the ALB |
| DB_sg | Amazon RDS | Allow database connections exclusively from the application |

## 09. Create the ALB Security Group

Navigate to:

`EC2 → Security Groups → Create security group`

Configure:

| Setting | Value |
|---|---|
| Security group name | ALB_sg |
| Description | Security group for the Application Load Balancer |
| VPC | WebApp-VPC |

### Inbound Rules

| Type | Protocol | Port | Source |
|---|---|---|---|
| HTTP | TCP | 80 | 0.0.0.0/0 |

This rule allows incoming user requests from the internet to reach the Application Load Balancer.

### Outbound Rules

| Type | Protocol | Port | Destination |
|---|---|---|---|
| Custom TCP | TCP | 8080 | APP_sg |

This rule allows the Load Balancer to forward incoming requests to the application instances, where the WebApp will run on port 8080.

## 10. Create the WebApp Security Group

Navigate to:

`EC2 → Security Groups → Create security group`

Configure:

| Setting | Value |
|---|---|
| Security group name | APP_sg |
| Description | Security group for application EC2 instances |
| VPC | WebApp-VPC |

### Inbound Rules

| Type | Protocol | Port | Source |
|---|---|---|---|
| Custom TCP | TCP | 8080 | ALB_sg |

This rule only allows traffic through port 8080, which is the port intended for our WebApp once deployed. AWS allows us to select another Security Group as the source of an inbound rule. In this case, I chose ALB_sg because I only want the application instances to receive requests that have passed through the Load Balancer, rather than allowing direct access.

### Outbound Rules

| Type | Protocol | Port | Destination |
|---|---|---|---|
| PostgreSQL | TCP | 5432 | DB_sg |
| HTTP | TCP | 80 | 0.0.0.0/0 |

These rules accomplish two things:

- Allow traffic through port 5432 towards DB_sg (5432 is the default PostgreSQL port).
- Allow traffic to flow towards the internet. This is necessary because these instances are connected to a NAT Gateway.

## 11. Create the Database Security Group

Navigate to:

`EC2 → Security Groups → Create security group`

Configure:

| Setting | Value |
|---|---|
| Security group name | DB_sg |
| Description | Security group for the RDS database |
| VPC | WebApp-VPC |

### Inbound Rules

For PostgreSQL:

| Type | Protocol | Port | Source |
|---|---|---|---|
| PostgreSQL | TCP | 5432 | APP_sg |

This rule allows the traffic permitted by the APP_sg outbound rules to reach the database through port 5432.

### Outbound Rules

| Type | Protocol | Port | Destination |
|---|---|---|---|
| None | - | - | - |

No outbound rules are required for this basic database configuration. RDS can operate without initiating outbound connections.

## Security Groups Overview

After creating the three Security Groups, your configuration should look like this:

### Inbound Rules

| Security Group | Port | Allowed source |
|---|---|---|
| ALB_sg | 80 | 0.0.0.0/0 |
| APP_sg | 8080 | ALB_sg |
| DB_sg | 5432 | APP_sg |

### Outbound Rules

| Security Group | Port | Destination |
|---|---|---|
| ALB_sg | 8080 | APP_sg |
| APP_sg | 5432 | DB_sg |
| APP_sg | 80 | 0.0.0.0/0 |
| DB_sg | None | None |

Here, we can see that all three Security Groups have been successfully created. One should always verify that their respective inbound and outbound rules have been configured correctly.

![](imgs/final_sg_state.jpg)

# PHASE 3 — EC2 Instances and Auto Scaling

We already have the network infrastructure and security rules in place. The next step is to launch the instances that will host our WebApp. In AWS, this is done through the EC2 service, Amazon's virtual machine service.

Instead of manually launching individual EC2 instances, we will create a Launch Template that defines their configuration. The Auto Scaling Group will use this template to automatically provision EC2 instances across the two private application subnets.

This approach improves availability by ensuring that application capacity is distributed across multiple Availability Zones.

## 12. Create an EC2 Launch Template

Navigate to:

`AWS Console → EC2 → Launch Templates → Create launch template`

Configure:

| Setting | Value |
|---|---|
| Launch template name | WebApp_template |
| AMI | ubuntu-noble-24.0 |
| Instance type | t3.micro |
| Security group | APP_sg |
| Storage | Default |

For the AMI, I chose Ubuntu because it comes with the SSM Agent preinstalled (the method of authentication I will use later for remote access), and I have the most experience working with Debian-based operating systems.

I did not select a subnet in the Launch Template. The Auto Scaling Group will determine which subnet to use when launching instances, allowing it to maintain an instance running in each AZ.

Under:

`Advanced details → User data`

We can provide a startup script that automatically installs Docker whenever an EC2 instance is launched.

For this project, I will use Docker to run our WebApp through Docker Compose.

I will use the following script to install Git, Docker, and Docker Compose:

<single>bash
#!/bin/bash

# Update system packages
apt-get update -y
apt-get upgrade -y

# Install requirements
apt-get install -y \
    git \
    ca-certificates \
    curl

# Remove packages that conflict with the docker installation
sudo apt remove $(dpkg --get-selections docker.io docker-compose docker-compose-v2 docker-doc docker-buildx podman-docker containerd runc | cut -f1)

# Add Docker's official GPG key:
sudo apt update
sudo apt install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF

# Update apt again to refresh the changes
sudo apt update

# Install docker engine and compose
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# Enable the docker service
systemctl enable docker
systemctl start docker

# Give add the docker group to our user
usermod -aG docker ssm-user

# Create the root directory for our webapp 
mkdir -p /opt/webapp
chown ssm-user:ssm-user /opt/webapp
<single>

The Launch Template defines the configuration shared by all EC2 instances created by the Auto Scaling Group.

![Launch template creation](imgs/launch_template_creation.jpg)
![Launch template userdata](imgs/launch_template_userdata.jpg)

## 13. Create an Auto Scaling Group

Now that the Launch Template has been created, we can configure an Auto Scaling Group.

The Auto Scaling Group will automatically launch and manage EC2 instances using the configuration defined in `WebApp_template`.

It will also distribute instances across the two private application subnets to improve availability.

Navigate to:

`AWS Console → EC2 → Auto Scaling Groups → Create Auto Scaling group`

### Step 1 — Choose Launch Template

Configure the following:

| Setting | Value |
|---|---|
| Auto scaling group name | WebApp-asg |
| Launch template | WebApp_template |
| Launch template version | Default (Latest) |

By using the "Default" version, if we create a new default version of the Launch Template, the ASG will automatically use it when launching new instances.

Click **Next**.

### Step 2 — Choose Instance Launch Options

Under Network:

| Setting | Value |
|---|---|
| VPC | Your WebApp VPC |
| Availability Zones | Select both Availability Zones |
| Subnet 1 | App_Private-a |
| Subnet 2 | App_Private-b |

By selecting the two private subnets, the ASG will distribute instances across both AZs, maintaining one instance in each when we configure a desired capacity of two.

Click **Next**.

### Step 3 — Configure Advanced Options

Under Advanced options, configure:

| Setting | Value |
|---|---|
| Load balancing | No load balancer (for now) |
| Health checks | EC2 |
| Health check grace period | 300 seconds |
| Default instance warmup | 300 seconds |

We will configure and attach the Application Load Balancer in a later phase.

Health checks are automatic checks that determine whether instances are healthy and whether the group needs to replace them. In more critical systems, it would be optimal to reduce the time between these checks.

Click **Next**.

### Step 4 — Configure Group Size and Scaling

This section determines how many EC2 instances the Auto Scaling Group should maintain.

Configure:

| Setting | Value |
|---|---|
| Desired capacity | 2 |
| Minimum capacity | 2 |
| Maximum capacity | 4 |

**Why these values?**

- **Desired capacity: 2** — Start with two EC2 instances.
- **Minimum capacity: 2** — Always maintain at least two instances.
- **Maximum capacity: 4** — Allow the group to scale up to four instances when needed.

This ensures that the application has at least two instances available under normal operation.

Under automatic scaling, select:

`No scaling policies`

Scaling is not the main focus of this project, so I will not configure any scaling policies.

Click **Next**.

### Step 5 — Add Notifications (Optional)

AWS allows us to configure notifications when instances are launched, terminated, or experience other lifecycle events.

For this project, I will skip this section. However, in a real production environment, these notifications would be important for engineers to identify and respond quickly to instance deployment issues.

Click **Next**.

### Step 6 — Add Tags

Add the following tags:

| Key | Value | Propagate at launch |
|---|---|---|
| Name | WebApp-EC2 | Yes |
| Project | WebApp | Yes |
| Environment | Production | Yes |

These tags will help us identify and manage the EC2 instances created by the Auto Scaling Group.

Click **Next**.

### Step 7 — Review and Create

Review the configuration:

| Component | Configuration |
|---|---|
| Auto Scaling Group | WebApp-asg-ASG |
| Launch Template | WebApp-template |
| VPC | WebApp VPC |
| Subnets | The two private application subnets |
| Desired capacity | 2 |
| Minimum capacity | 2 |
| Maximum capacity | 4 |
| Health checks | EC2 |
| Scaling policy | None |

![asg_review_1](imgs/asg_1.jpg)
![asg_review_2](imgs/asg_2.jpg)
![asg_review_3](imgs/asg_3.jpg)

If everything looks correct, click:

**Create Auto Scaling group**

## 14. Verify EC2 Instance Deployment

After creating the Auto Scaling Group, AWS should automatically provision two EC2 instances.

Navigate to:

`AWS Console → EC2 → Instances`

You should see two instances with the name:

`WebApp-EC2`

Wait until both instances reach the following state:

- Instance state: Running
- Status checks: 2/2 checks passed

### Verify AZ Distribution

Check the AZ column.

Ideally, the instances should be distributed as follows:

| Instance | AZ | Subnet |
|---|---|---|
| WebApp-EC2-1 | AZ-A | App_Private-a |
| WebApp-EC2-2 | AZ-B | App_Private-b |

The Auto Scaling Group balances instances across the selected AZs, although the exact distribution can vary temporarily during provisioning or replacement.

![](imgs/ec2_check.jpg)

## 15. Verify Auto Scaling Group Health

Since I configured a minimum capacity of two instances, we can test whether the ASG is working properly.

### Test Automatic Instance Replacement

We can perform a simple test to verify that Auto Scaling works as expected.

1. Navigate to `EC2 → Instances`.
2. Select one of the instances managed by `WebApp-ASG`.
3. Choose `Instance state → Terminate instance`.
4. Wait for the Auto Scaling Group to detect that the number of instances has dropped below its desired capacity.

AWS should automatically launch a replacement instance.

The Auto Scaling Group should return to two running instances without requiring manual intervention.

![](imgs/terminate_instance_test.jpg)
![](imgs/automatic_reinit.jpg)

# PHASE 4 — Application Load Balancer

Next, I configured an Application Load Balancer (ALB). The ALB routes incoming traffic based on the configured protocol and port, forwarding requests to either a specified URL or a Target Group, which is a group of registered instances.

The ALB will operate across two AZs, using the public subnets, and forward incoming requests to healthy EC2 instances located in the private application subnets.

We will use a Target Group to register the EC2 instances and configure health checks to monitor their availability.

## 16. Create the Target Group

Before configuring the ALB, we need to create a Target Group.

Navigate to:

`EC2 → Target Groups → Create target group`

Configure:

| Setting | Value |
|---|---|
| Target type | Instances |
| Target group name | WebApp-instances |
| Protocol | HTTP |
| Port | 8080 |
| VPC | WebApp-VPC |
| Protocol version | HTTP1 |

The port used to forward requests is 8080, since the WebApp will be deployed to listen on that port. I chose HTTP because configuring TLS certificates was not part of the scope of this project.

### Configure Health Checks

Configure the health checks as follows:

| Setting | Value |
|---|---|
| Health check protocol | HTTP |
| Health check path | / |
| Health check port | Traffic port |
| Healthy threshold | 2 |
| Unhealthy threshold | 2 |
| Timeout | 5 seconds |
| Interval | 30 seconds |
| Success codes | 200 |

Health checks allow the ALB to determine whether an application instance is healthy enough to receive incoming requests.

The difference between these health checks and the ASG health checks is that the ASG checks whether the instances themselves are running properly, while the ALB sends HTTP requests to the configured health check path to verify that the application responds successfully. If an instance returns an unsuccessful response, the ALB stops directing traffic towards it.

We will associate the EC2 instances with this Target Group through the Auto Scaling Group in the next phase.

![Target Group creation](imgs/alb_target-group.jpg)

## 17. Create the Application Load Balancer

Navigate to:

`AWS Console → EC2 → Load Balancing → Load Balancers → Create Load Balancer`

Select:

`Application Load Balancer`

Configure:

| Setting | Value |
|---|---|
| Load balancer name | WebApp-alb |
| Scheme | Internet-facing |
| IP address type | IPv4 |
| VPC | WebApp-VPC |
| Availability Zones | AZ A and AZ B |
| Subnet AZ A | Public-a |
| Subnet AZ B | Public-b |
| Security Group | ALB_sg |

The ALB is a single logical resource distributed across multiple Availability Zones. We do not need to create two separate load balancers for each public subnet, as the diagram might suggest.

### Configure the ALB Listener

During the ALB creation process, configure the listener to handle incoming HTTP traffic.

For this project, I configured a single listener:

| Setting | Value |
|---|---|
| Listener protocol | HTTP |
| Listener port | 80 |
| Default action | Forward to WebApp-instances target group |

![](imgs/http_listener.jpg)

Since this project uses HTTP only, there is no need to request or configure an SSL/TLS certificate through AWS Certificate Manager (ACM). In a real production application, you would want to configure HTTPS, since HTTP traffic is not encrypted in transit.

Once configured, the ALB will accept incoming HTTP connections and forward requests to the registered EC2 instances through `WebApp-instances` on port 8080.

![Application Load Balancer creation](imgs/alb_creation.jpg)

# PHASE 5 — Remote EC2 Access and Manual Code Deployment

The next step is to establish remote access to the EC2 instances so that we can deploy the WebApp.

Since these instances do not have public IP addresses, we cannot connect to them directly over the internet using traditional SSH access.

A secure alternative is to use **AWS Systems Manager (SSM) Session Manager** to establish remote terminal sessions through the AWS Console.

This approach allows us to manage our private EC2 instances without exposing SSH to the internet, distributing SSH private keys, or deploying a bastion host (an intermediary instance located in a public subnet).

We will also configure the necessary IAM permissions to allow both EC2 instances and authorized administrators to use Systems Manager.

## IAM Roles

IAM (Identity and Access Management) is an AWS service that allows us to securely control who can access our AWS resources and what actions they can perform.

An IAM Role is an identity in AWS that provides temporary permissions to whoever or whatever assumes it. In my case, I will create an IAM role that allows the EC2 instances to communicate with SSM and establish remote sessions, as explained later.

First, we need to create an IAM role that allows our EC2 instances to communicate with AWS Systems Manager.

Navigate to:

`AWS Console → IAM → Roles → Create role`

Configure:

| Setting | Value |
|---|---|
| Trusted entity type | AWS service |
| Use case | EC2 |
| Role name | EC2-SSM-Role |

### Attach Permissions

Under Permissions policies, search for and attach the following AWS-managed policy:

`AmazonSSMManagedInstanceCore`

This policy provides the permissions required for the EC2 instances to communicate with Systems Manager and establish sessions through SSM.

Click **Create role**.

![](imgs/IAM_role.jpg)

## 18. Attach the IAM Role to the EC2 Instances

Now that the IAM role has been created, we need to associate it with the EC2 instances managed by our Auto Scaling Group.

Navigate to:

`AWS Console → EC2 → Instances`

Select the first application instance.

Choose:

`Actions → Security → Modify IAM role`

Select:

`EC2-SSM-Role`

Click **Update IAM role**.

Repeat the process for the second EC2 instance.

**Important:** Both instances need the same IAM role to communicate with Systems Manager.

![](imgs/IAM_ec2_setup.jpg)

For instances managed by an Auto Scaling Group, it is also recommended to attach the IAM instance profile to the Launch Template. This ensures that newly launched or replacement instances automatically receive the same permissions.

Navigate to:

`EC2 → Launch Templates → WebApp-Launch-Template → Modify template`

Under Advanced details, locate:

`IAM instance profile`

Select the instance profile associated with `EC2-SSM-Role`.

Create a new Launch Template version and update the Auto Scaling Group to use that version for future instances.

![](imgs/IAM_ec2_template_mod.jpg)

Also set this new version as the default and delete the previous one.

![](imgs/IAM_ec2_template_del.jpg)

## 19. Systems Manager Connectivity

Since our EC2 instances are deployed in private subnets, they need a way to communicate with AWS Systems Manager.

Our architecture already includes two NAT Gateways, one in each Availability Zone.

Since the private application subnets have outbound internet connectivity through these NAT Gateways, the EC2 instances can use them to communicate with Systems Manager.

No additional VPC endpoints are required for this approach.

Verify that:

- The private subnet route tables have the appropriate NAT Gateway default routes.
- The EC2 instances can establish outbound HTTP connections.
- The Systems Manager Agent (SSM Agent) is installed and running.

Some AMIs, such as Debian-based ones, do not come with SSM preinstalled. The Ubuntu AMI normally includes the SSM Agent.

## 20. IAM Users and Permissions

In a real production environment, it would be ideal to configure different users with different permission levels. This would allow senior engineers to have sufficient permissions to modify critical infrastructure, while junior engineers could only modify specific aspects of it. This increases security and helps prevent potential human errors.

In this case, since the main focus is the infrastructure, I did not configure additional users, permissions, or trust policies.

## 21. Connect to the Private EC2 Instances

Once the IAM permissions and Systems Manager connectivity have been configured, we can establish remote terminal sessions.

Navigate to:

`AWS Console → EC2 → Instances`

Select one of the application instances.

Click:

`Connect → Session Manager → Connect`

AWS will establish a terminal session directly inside the selected EC2 instance.

![](imgs/ec2_ssm_connection.jpg)
![](imgs/ec2_console.jpg)

If Session Manager is unavailable or the connection fails, verify that:

- The EC2 instance has the `EC2-SSM-Role` instance profile.
- The SSM Agent is installed and running (the AMI may not come with the SSM Agent preinstalled).
- The instance has outbound HTTP connectivity.
- Your IAM user or role has permission to start a session.

## 22. Deploy the TrustBoundary-LABS Application

Now that we can remotely access our private EC2 instances through AWS Systems Manager, we can install Git, clone our repository, and deploy our security lab application.

For this project, I will use **TrustBoundary-LABS**, a repository containing several web security labs designed to demonstrate common application vulnerabilities in a controlled environment.

One of the labs includes a **Cross-Site Scripting (XSS)** exercise, which will be particularly useful. Later in the project, I will deploy an Amazon RDS database and connect it to the application.

### Manual Deployment

In a real-world production environment, application deployment would typically be automated through a CI/CD (Continuous Integration / Continuous Delivery) pipeline. Such a pipeline could integrate with GitHub to automatically retrieve new code, run automated tests, build Docker images, and deploy updated application versions to the EC2 instances whenever changes are pushed to the repository.

Tools such as **GitHub Actions, AWS CodePipeline, and AWS CodeDeploy** can be used to implement these workflows.

However, building and maintaining a complete CI/CD pipeline requires additional knowledge and would introduce another area of complexity beyond the current scope of this project. Since the primary objective is to demonstrate AWS infrastructure design, networking, security, and service integration, I decided to keep the application deployment manual at this stage.

I therefore connected to the private EC2 instances through **AWS Systems Manager Session Manager**, installed Git, and cloned the TrustBoundary-LABS repository directly from GitHub.

After cloning the repository, I deployed the application using Docker Compose:

<single>bash
git clone <repository-url>
cd <root-directory>
sudo docker compose up -d
<single>

![](imgs/code_deployed.jpg)

The image shows that the application has been successfully deployed and is listening on port 8080, as configured in our Security Groups.

**This process must be repeated on both EC2 instances.**

![](imgs/both_healthy.jpg)

Once the application was running, I verified that it was accessible through the URL provided by the Application Load Balancer. The ALB forwards incoming HTTP traffic to the EC2 instances registered in `WebApp-TG`, allowing the application to be accessed without exposing the private EC2 instances directly to the internet.

![](imgs/application_running.jpg)

Although the deployment is currently manual, a CI/CD pipeline could be introduced as a future improvement to automate application updates, testing, and deployments.

# PHASE 6 — Amazon RDS and Database Integration

The final phase of this project consists of deploying an Amazon RDS database and integrating it with our WebApp.

So far, we have deployed the application across two Availability Zones, configured an Application Load Balancer to distribute incoming traffic, and implemented Auto Scaling to maintain application capacity.

However, the application still needs a persistent database to store and retrieve user-submitted information.

For this purpose, we will use **Amazon RDS for PostgreSQL**.

Amazon RDS is a managed relational database service that handles database provisioning, backups, maintenance, monitoring, and high availability.

Ideally, I would have configured an RDS Multi-AZ deployment to improve database availability and provide automatic failover in case of an AZ failure. However, the AWS free plan does not allow me to select that option. The configuration process would be largely the same, and in a production environment, the main difference would be selecting the Multi-AZ option, since replication and failover are managed by the RDS service.

Our database will be deployed inside the two private database subnets, ensuring that it cannot be accessed directly from the public internet.

## 23. Create a DB Subnet Group

Before creating the RDS instance, we need to create a DB Subnet Group.

A subnet group tells Amazon RDS which subnets it can use when provisioning database resources.

Since we want to support a Multi-AZ deployment, the subnet group must include subnets in at least two different Availability Zones.

Navigate to:

`AWS Console → RDS → Subnet Groups → Create DB Subnet Group`

Configure:

| Setting | Value |
|---|---|
| Name | webapp_db_subnets |
| Description | Subnets for the webapp db |
| VPC | WebApp-VPC |
| Availability Zones | AZ A and AZ B |

Under Subnets, select:

- DB_Private-a
- DB_Private-b

Verify that both subnets belong to the correct Availability Zones.

Click **Create**.

![](imgs/rds_subnet_group.jpg)

## 24. Create the RDS Database

Navigate to:

`AWS Console → RDS → Databases → Create database`

### Database Configuration

Configure the database engine and credentials.

| Setting | Value |
|---|---|
| Engine | PostgreSQL |
| Engine version | PostgreSQL 16 |
| Template | Free Tier (only one available in my case) |
| DB instance identifier | webapp-db |
| Master username | postgres |
| Credentials management | Self-managed |
| Initial database name | postgres |

### Availability and Durability

Under Availability and durability, select:

**Multi-AZ DB instance deployment**

This provisions a primary database instance and a standby replica in a different Availability Zone.

The standby replica is maintained by AWS and is not directly accessible for normal read operations.

If the primary database becomes unavailable, Amazon RDS can automatically fail over to the standby instance.

This improves database availability without requiring us to manually manage database replication.

**Disclaimer:** In my case, since I am using the AWS free trial, I can only select the **Single-AZ DB instance deployment**. However, the database integration process remains largely the same, so I deemed this configuration sufficient for the project.

### Connectivity Configuration

Under Connectivity, configure:

| Setting | Value |
|---|---|
| Compute resource | Don't connect to an EC2 compute resource automatically |
| VPC | WebApp-VPC |
| DB subnet group | webapp_db_subnets |
| Public access | No |
| VPC Security Group | DB_sg |
| Availability Zone | No preference |
| Database port | 5432 |

**Important:** Make sure Public Access is disabled.

The database should only be reachable from resources inside our VPC that are explicitly permitted by the Security Group rules.

Click **Create database**.

![](imgs/rds_creation.jpg)

## 27. Connect to the RDS Database

Now that the database is available, we can test connectivity from one of our private EC2 instances.

First, connect to an application instance using:

`EC2 → Instances → Select WebApp-EC2 → Connect → Session Manager`

Once inside, we can test connectivity to the database. The first step will depend on the chosen operating system, since we also need to install the `psql` CLI tool to interact with PostgreSQL.

Verify the installation:

<single>bash
psql --version
<single>

Now connect using the RDS endpoint:

<single>bash
psql \
-h <RDS-ENDPOINT> \
-p 5432 \
-U postgres \
-d postgres
<single>

Enter the database password when prompted.

If the connection succeeds, you should see:

<single>text
postgres=>
<single>

We can now verify the database connection:

<single>sql
SELECT current_database();
<single>

This confirms that our private EC2 instance can successfully communicate with Amazon RDS over the VPC network.

![](imgs/rds_connection.jpg)

## 28. Create the Application Database Table

For our TrustBoundary-LABS application, we will use the Stored XSS lab to demonstrate database persistence.

The application needs a table to store user-submitted content. There is an `init.sql` script in the project containing the following SQL statement:

<single>sql
CREATE TABLE IF NOT EXISTS stored_xss (
    post_id SERIAL PRIMARY KEY,
    create_time TIMESTAMP DEFAULT NOW(),
    body TEXT NOT NULL
);
<single>

This creates a table with three columns:

| Column | Type | Purpose |
|---|---|---|
| post_id | SERIAL | Automatically incrementing primary key |
| create_time | TIMESTAMP | Records when the content was submitted |
| body | TEXT | Stores the submitted content |

Execute the statement and verify that the table was successfully created:

<single>bash
psql \
  -h <RDS-ENDPOINT> \
  -p 5432 \
  -U postgres \
  -d postgres \
  -f init.sql
<single>

![](imgs/rds_table_created.jpg)

As we can see in the image above, the `init.sql` script was executed successfully. In my case, I had already created the table, so the output includes a notice indicating that it already existed.

## 29. Connect the WebApp to Amazon RDS

The final step is configuring the application to use our newly created RDS database instead of a locally running PostgreSQL container.

We need to update the application's database connection configuration.

The application should use the following connection parameters:

| Parameter | Value |
|---|---|
| Database host | RDS endpoint |
| Database port | 5432 |
| Database name | postgres |
| Database username | postgres |
| Database password | RDS master password |
| Database engine | PostgreSQL |

The database endpoint should be configured using the RDS DNS endpoint.

Credentials should be supplied securely through environment variables or AWS Secrets Manager. They should never be committed to the GitHub repository.

In my case, I simply modified the environment variables in my `.env` file:

<single>bash
DB_HOST=<endpoint>.rds.amazonaws.com
DB_PORT=5432
DB_DATABASE=postgres
DB_USERNAME=postgres
DB_PASSWORD=<password>
<single>

After updating the configuration and restarting the application containers:

![](imgs/webapp_database_interaction.jpg)

The application now appears to successfully interact with the database and store the submitted message. We can also verify that the data has been persisted by querying the database through the `psql` CLI tool:

![](imgs/message_in_database.jpg)

# Conclusion

Through this project, I gained hands-on experience designing and deploying a highly available three-tier architecture on AWS.

The project allowed me to work with several core AWS services and tools, including VPC, EC2, Auto Scaling, Application Load Balancer, NAT Gateways, IAM, Systems Manager, and RDS.

I also gained practical experience with Linux administration, Docker, Docker Compose, PostgreSQL, network troubleshooting, and application deployment.

Potential improvements and future additions include:

- Implementing automated CI/CD deployments.
- Adapting the architecture to use Amazon S3 buckets for storing user files.
- Configuring HTTPS using AWS Certificate Manager.
- Implementing CloudWatch dashboards, alarms, and centralized logging.
- Replacing broad IAM permissions with more restrictive policies.
- Managing database credentials through AWS Secrets Manager.
- Configuring application-level health checks and CPU-based Auto Scaling policies.

The final result is a functional three-tier AWS architecture demonstrating network segmentation, controlled communication between services, application availability, and managed database integration.