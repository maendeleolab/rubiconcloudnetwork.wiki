
# Intra region

![](https://github.com/maendeleolab/maendeleolab/blob/main/images/vpc_peering_lab.png)

What is being created ?

The scripts developed for this lab will create the following resources. 
1. Two VPCs (2 CIDR blocks each, subnets in 2 AZs, public and private route tables and internet gateway).
2. A VPC peering will be established between the VPCs to route traffic for the primary subnets.
3. 2 elastic ipv4 addresses in each VPC for the public NAT gateways. 
4. 2 public NAT gateways in each VPC. 1 in each AZ (Only two AZs used). 
5. 1 instance connect endpoint for each VPC to permit users to access the instances without a bastion host.
6. 1 instance in each VPC private subnet.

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

# Inter region (Coming soon...)