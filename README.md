.	Root cause analysis revealed:

o	Static assets (HTML, CSS, JS) were hosted on a single VM origin.
o	No CDN or DNS-level load balancing was configured.
o	All traffic was routed to one VM, creating a bottleneck and poor global performance.

Task
•	As the Cloud Architect, I was responsible for:
o	Designing a scalable, globally distributed architecture using Azure/AWS services.
o	Implementing DNS-level load balancing and CDN caching for static assets.
o	Ensuring governance, tagging, and cost management across dev, test, and prod environments.
o	Providing secure file sharing and VM-to-storage connectivity for internal teams.

Action

Networking & Security
•	Azure VNet / AWS VPC:
o	Created isolated networks with public subnets for web servers.
o	Configured NSG/Security Groups to allow inbound HTTP/HTTPS traffic only.
o	Enabled firewall rules and TLS termination at load balancer/CDN.
Compute Layer
•	Provisioned two VMs (Ubuntu/Windows) in separate availability zones.
•	Installed Apache/Nginx/IIS web servers.
•	Deployed identical LiveDocApp content to ensure redundancy.
Load Balancing
•	Configured Azure Load Balancer / AWS ALB:
o	Frontend IP for public access.
o	Backend pool with both VMs.
o	Health probes on port 80.
o	Load balancing rules for HTTP/HTTPS.
Global Traffic Management
•	Implemented Azure Traffic Manager / AWS Route 53:
o	Performance-based routing to direct users to nearest region.
o	Configured failover policies for high availability.
o	Integrated DNS zone with custom domain (livedocapp.com).
Static Content Optimization
•	Uploaded static assets to Azure Storage Static Website / AWS S3.
•	Configured Azure CDN / AWS CloudFront:
o	Origin set to storage bucket.
o	Enabled compression, caching, and HTTPS-only access.
o	Applied WAF rules for security (SQLi/XSS protection).
Governance & Cost Management
•	Azure Policy / AWS SCP:
o	Enforced mandatory tagging (Environment, Owner, CostCenter).
o	Blocked deployments without compliance.
•	Cost Management:
o	Separate subscriptions/accounts for Dev, Test, Prod.
o	Configured budgets and alerts.
o	Applied lifecycle rules for storage (Cool/Archive tiers).
Collaboration & Storage
•	Created Blob container / S3 bucket for teammate file sharing.
•	Applied RBAC roles / IAM policies for secure access.
•	Enabled SAS tokens / Pre-signed URLs for temporary sharing.
VM-to-Storage Connectivity
•	Linux VMs:
o	Configured Blobfuse2 / s3fs-fuse to mount cloud storage.
o	Enabled IAM role/Managed Identity for secure authentication.
•	Windows VMs:
o	Mounted Azure Files SMB / AWS Storage Gateway.
o	Configured AD integration for identity-based access.
Documentation
•	Delivered:
o	Architecture diagrams (network, compute, CDN, DNS).
o	Workflow documentation with step-by-step deployment.
o	Teardown guides for resource cleanup.
o	Cost governance policies and compliance notes.

Result
•	Achieved global availability and performance improvements:
o	CDN edge caching reduced page load times by >50%.
o	Traffic Manager/Route 53 routed users to nearest region, lowering latency.
o	Load balancer ensured redundancy and fault tolerance.
•	Governance ensured cost transparency and prevented resource sprawl.
•	Internal teams securely shared files and mounted storage on VMs.
Client Impact
•	LiveDocApp became globally accessible, secure, and performant.
•	Improved patient experience and compliance alignment.

Attached related file with all the steps and screenshots
