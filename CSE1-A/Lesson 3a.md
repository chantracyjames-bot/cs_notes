### < [Back](./Lesson%202.md)
# > [CSE1-A](./CSE1-A.md) - Information Management
### Lesson 3a
---
## Main Quest #1 - Cloud Computing Essentials
1. _Amazon S3_ provides storage and retrieval of any amount of data from anywhere on the web.
2. In _Amazon S3_, data is stored as objects (files, and their associated metadata) within containers called _buckets_.
3. This solution uses an _S3_ bucket to host a static website, capable of handling unlimited traffic volumes cost-effectively, removing the need for traditional web server management.
4. This _S3_ bucket stores both the HTML file and supporting assets (such as client-side scripts and style sheets) required for website functionality. Any _S3_ bucket can be enabled for static website hosting.
5. When configured for website hosting, the _S3_ bucket receives a dedicated URL. Requests to this URL prompt Amazon _S3_ to serve the bucket's designated root object (typically the main HTML file).
6. Access to the _S3_ bucket and its contents is controlled through permissions, which are defined in a _bucket policy_.
7. A _bucket policy_, written in _JSON_ format, specifies who can access the bucket and what operations they can perform.
8. _JSON_ is a standardized data format that's both human-readable and machine-readable, widely used across _AWS_ services and applications.
9. When city residents across the web portal for beach wave information, their browsers send _GET_ requests to the static webpage's _URL_, which serves the _index.html_ root object.
10. The root object can be renamed from _index.html_ to _waves.html_, with _S3_ bucket settings updated accordingly to reference the new filename.

## Main Quest #2 - Cloud First Steps
1. This solution enhances the island's stabilization system reliability and availability by migrating its computational module from on-premises infrastructure to the _AWS Global Infrastructure_.
2. The computational module migration uses _Amazon EC2 compute Capacity_ in the US East (N. Virginia) Region.
3. An _AWS_ region is a geographical cluster of data centers. Each Region contains three or more _Availability Zones_ (_AZs_), providing a 99.99% _service-level agreement_ (_SLA_). Each _AZ_ consists of one or more discrete data centers with redundant power, networking, and connectivity.
4. The computational module's data resides on _Amazon EBS_ volume attached to the _EC2_ instance. _Amazon EBS_ delivers high-performance block storage optimized for _Amazon EC2_.
5. The module is accessible through its public _IP address_ (such as 192.168.2.1) or _DNS_ name (such as example.com).
6. Availability improvements are achieved by running computational module on separate _EC2_ instances across multiple _AZs_ within the region. _AZs_ are identified by an _AWS Region_ code with a letter identifier (for example, us-east-1a).

## Main Quest #3 - Computing Solutions
1. This solution explores different methods for connecting to _Amazon EC2_ instances and retrieving instance data.
2. _Session Manager_, a capability of _AWS Systems Manager_, offers a secure node management without requiring inbound ports, bastion hosts, _SSH_ key management.
3. _SSH_ connectivity through local terminal software provides a traditional access method but requires management and distribution of key pairs.
4. _EC2 Instance Connect_ implements _AWS Identity and Access Management (IAM)_ policies and principals for _SSH_ access control, removing _SSH_ key management requirements.
5. Instance metadata details (such as instance ID and type) become accessible through a web browser by configuring the instance metadata service and implementing user-data commands.
6. Compute performance can be scaled by modifying the _EC2_ instance type to a larger size, such as _m4.large_.

## Main Quest #4 - Cloud Economics
1. _AWS Pricing Calculator_ creates estimates for _AWS_ use cases, providing solution modeling, price point exploration, and detailed cost calculation review before implementation.
2. On _AWS_, users can take control of costs and continuously optimize spending so that they pay for only the resources they actually need.
3. Using fixed resources as demand fluctuates can lead to overburdened servers during high-demand periods, potentially resulting in degraded customer service.
4. During low-demand periods, unused computing capacity creates cost inefficiencies.
5. _AWS_ resources provide elasticity, offering on-demand provisioning that aligns infrastructure capacity with actual demand.
6. The alignment of infrastructure to demand is achieved through scaling.
7. During increased demand, services can scale out _horizontally_ by adding more resources (such as _EC2_ instances) to the infrastructure.
8. As demand decreases, systems can scale down by reducing the number of active resources.
9. _AWS Pricing Calculator_ generates no-commitment estimates, helping users explore service options, plan budgets, identify cost-saving opportunities, and make informed architectural decisions.

## Main Quest #5 - Networking Concepts
1. This solution demonstrates a network architecture that restricts internet traffic to designated public _AWS_ resources.
2. The architecture deploys web and database servers within a _virtual private cloud_ (_VPC_), providing a logically isolated network environment in the _AWS Cloud_.
3. A web server with a public _IP address_ resides in a public subnet, enabling internet accessibility.
4. The web server's security group permits _HTTP_ traffic through port 80.
5. The _VPC_ route table directs internet traffic through an internet gateway exclusively to the public subnet.
6. A database server operates in a private subnet, isolated from direct internet access through route table configuration.
7. Database connectivity requires security group configuration permitting web server access through port 3306.