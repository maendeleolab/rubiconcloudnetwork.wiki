
![](https://github.com/maendeleolab/maendeleolab/blob/main/images/ipv6_privatelink.png)


> What is being created ?

We are deploying resources to experiment with IPV6 access to a service using AWS privatelink. 
The scenario is, an ipv6 host (src) in a vpc named "boto3_vpc3" hosted in us-west-2 will have access to a service name "rubiconcloud service" in us-east1.

src in vpc3 (us-west-2) <---inter region vpc peering ---> (us-east-1) vpc1 endpoint <---privatelink---> nlb in vpc2 <---> targets

The following resources will be created.
1. 2 VPCs in us-east-1 (2 CIDR blocks each, subnets in 2 AZs, public, private route tables, protected route tables for ipv6 and internet gateway).
2. 1 VPC in us-west-2 (2 CIDR blocks, subnets in 2 AZs, public, private route tables, protected route tables for ipv6 and internet gateway).
3. An inter region VPC peering will be established between us-east-1 and us-west-2. An intra region VPC peering in us-east-1 between VPC1 and 2.
4. A dualstack network load balancer (NLB), a target group plus two target instances in VPC2.
5. 1 private instance in each VPC.
5. 1 instance connect endpoint inside the private subnet for each VPC to permit users to access the instances without a bastion host.

> Note:
The following resources are optional. Please refer to this [page](https://github.com/maendeleolab/rubiconcloudnetwork/wiki/VPC-Peering-Labs) for the scripts.<br>
NAT Gateways<br>
Flow logs<br>

Use the following commands. If you don't have the project yet, you can clone it at this [location](https://github.com/maendeleolab/rubiconcloudnetwork).

```
# Create vpc, ipv6 subnets, nlb, target group, vpc peering, connect endpoints and instances resources.
./vpcs.py && ./ipv6_subnets.py && ./elb_lab.py && ./vpc_peering_lab.py && ./connect_endpoints.py && ./instances.py

# Note: This is a working progress. Run the following scripts again. I need to code to check the state of the NLB
# when it is being created. The script needs to wait for the resources to be ready. The same applies to vpc peering
./elb_lab.py && ./vpc_peering_lab.py

# After testing the lab, use the scripts below to delete the resources that cost you money.
./delete_instances.py && ./delete_elb.py
```

Please refer to the [youtube tutorial](https://youtu.be/fTmP7ZfNuAU) for guidance.
