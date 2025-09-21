# Secure-Multi-Region-VPC-on-Google-Cloud
Designed and deployed a custom multi-region Virtual Private Cloud (VPC) on Google Cloud with secure networking, custom firewall rules, and multi-region Compute Engine instances

I wanted to simulate a real-world situation where a company needs to host workloads across multiple regions in Google Cloud for resilience and availability. The default VPC wasn’t enough because it automatically creates subnets and firewall rules I didn’t want — I needed a clean, custom VPC where I control the IP ranges, the regions, and the security rules.

# The problem was: 
How do I design and deploy a secure VPC that stretches across regions, connect workloads (VMs) inside it, and make sure traffic is properly filtered and secured? This project shows the steps I took to solve that exact scenario.

# What I built 
.\ Custom VPC network (manual mode) with subnets in two regions.
.\ Compute Engine VM instances deployed in separate regions and attached to the custom VPC.
.\ Custom firewall rules scoped by tags (SSH, ICMP, Web) — avoided default wide-open rules.
.\ Validation steps to confirm internal connectivity and secure external access.
.\ Documentation: architecture diagram, console screenshots, and a short runbook.

