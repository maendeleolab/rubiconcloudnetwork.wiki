
# VPC Peering Lab

![](https://github.com/maendeleolab/maendeleolab/blob/main/images/vpc_peering_lab.png)

What is being created ?

The scripts developed for this lab will create the following resources. 
1. Two VPCs (2 CIDR blocks each, subnets in 2 AZs, public and private route table, internet gateway).
2. A VPC peering will be established between the VPCs to route traffic for the primary CIDRs.
3. A NAT gateway in each AZ (Only two AZ).
4. An instance connect endpoint to permit users to access the instances without a bastion host.
5. 1 instance will be deployed in each VPC private subnet.

Disclaimer: NAT, connect endpoints and the instances do cost $. 

Use the following commands to try. Kindly pay close attention to the comments #
```
# From rubiconcloudnetwork folder access the
# infrastructure folder
cd infrastructure
# The command deploys the VPC peering lab (Very first lab!)
python3 vpc_peering_lab.py
# The command deletes all the resources created
# Note: You will have to run the command twice or more until
# all resources are deleted.
python3 delete_all_labs.py
# If you just want to delete the resources that cost $, run the commands below
# Deletes the intances
python3 delete_instances.py
# Deletes the NAT gateways and releases the public ipv4 addresses
python3 delete_nat_gateways.py
```