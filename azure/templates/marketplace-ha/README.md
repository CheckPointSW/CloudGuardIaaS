# Check Point CloudGuard Network Security High Availability for Azure

Check Point CloudGuard Network Security delivers advanced, multi-layered threat prevention to protect customer assets in Azure from malware and sophisticated threats. As a Microsoft Azure certified solution, CloudGuard Network Security enables you to easily and seamlessly secure your workloads while providing secure connectivity across your cloud and on-premises environments.

Benefits:

· Advanced threat prevention and traffic inspection

· Integrated with Azure Security Center and Azure Sentinel

· Provides consistent security policy management, enforcement, and reporting with a single pane of glass, using Check Point Unified Security Management


<a href="https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FCheckPointSW%2FCloudGuardIaaS%2Fmaster%2Fazure%2Ftemplates%2Fmarketplace-ha%2FmainTemplate.json/createUIDefinitionUri/https%3A%2F%2Fraw.githubusercontent.com%2FCheckPointSW%2FCloudGuardIaaS%2Fmaster%2Fazure%2Ftemplates%2Fmarketplace-ha%2FcreateUiDefinition.json">
 <img src="https://aka.ms/deploytoazurebutton" alt="Deploy to Azure" />
</a>


To deploy with full control over all the template options use: [Full Control Deployment](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FCheckPointSW%2FCloudGuardIaaS%2Fmaster%2Fazure%2Ftemplates%2Fmarketplace-ha%2FmainTemplate.json)


## Public IPs, External Load Balancer and Cluster VIPs

These settings can be combined, except that cluster VIPs require member public IPs.

- `deployPublicIPs` (`yes`/`no`, default `yes`) - deploy a public IP for each cluster member. `no` also disables the public IP prefix.
- `deployExternalLoadBalancer` (`yes`/`no`, default `yes`) - deploy the external load balancer with its own frontend public IP.
- `VipsNumber` (0-10, default 1) - number of cluster VIPs on eth0. Each VIP gets a public IP. A value above 0 requires `deployPublicIPs = yes`. When an additional NIC is deployed, eth2 gets one more VIP.
  - `0` deploys no cluster VIP on any NIC.
  - `0` requires a gateway image that supports deployment without cluster VIPs.
- `VipNames` - comma-separated public IP names for the additional eth0 VIPs (VIP 2 and up).
- On failover the active member moves the VIPs using the Azure API.
- Without member public IPs, the members have no outbound internet path in this topology. If one is needed, add a NAT gateway or similar.
- The internal load balancer is always deployed.
- Set these values when deploying a new cluster.
