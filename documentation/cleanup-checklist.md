# Resource cleanup checklist

The lab resources are to be deleted after the documentation and screenshot evidence have been reviewed, to avoid ongoing Azure usage and quota consumption.

Before deletion:

- [ ] Confirm that the GitHub repository contains the README, architecture, implementation notes, security notes, validation results, and screenshots.
- [ ] Confirm the resource group name and inspect its complete resource list.
- [ ] Identify any resource in the group that belongs to another project or workload.
- [ ] Export or retain any evidence that must be kept before deleting the resources.

Expected project resources to review include:

- Azure VPN Gateway and its public IP configuration.
- Site-to-Site VPN connection and Local Network Gateway.
- Branch VPN appliance VM, NIC, disks, and public IP.
- Branch test VM, NIC, disks, and NSG.
- Azure workload VM, NIC, disks, and workload NSG.
- Hub and branch VNets, subnets, route table, and route associations.
- Any project-specific supporting resources.

Delete only after confirming the resource group contains no unrelated resources. If the entire resource group is dedicated to this lab, deleting the resource group is the simplest cleanup method.
