
# Intra region

![](https://github.com/maendeleolab/maendeleolab/blob/main/images/vpc_peering_lab.png)

**What is being created ?**

The scripts developed for this lab will create the following resources. 
1. Two VPCs (2 CIDR blocks each, subnets in 2 AZs, public, private route tables and internet gateway).
2. A VPC peering will be established between the VPCs to route traffic for the primary subnets.
3. 2 elastic ipv4 addresses in each VPC for the public NAT gateways. 
4. 2 public NAT gateways in each VPC. 1 in each AZ (Only two AZs used). 
5. 1 instance connect endpoint for each VPC to permit users to access the instances without a bastion host.
6. 1 instance in each VPC private subnet.

**Note:** NAT, connect endpoints and the instances do cost $. Remember to use the delete scripts after testing. 

Use the following commands to try. Kindly pay close attention to the comments #
```
# From rubiconcloudnetwork folder access the
# infrastructure folder
cd infrastructure

# The scripts below deploy the VPC peering lab (Very first lab!)
./vpcs.py && ./vpc_peering_lab.py

# If you want to deploy vpc flow logs and nat gateways.
./flowlogs.py && ./nat_gateways.py

# Run the scripts below to the resources.
# The delete_instances scripts deletes all instances,
# including connect endpoints.
./delete_instances.py

# Note: You will have to run the script below twice or more until
# all resources are deleted.
./delete_all_labs.py

# Deletes the NAT gateways and releases the public ipv4 addresses
./delete_nat_gateways.py
```

Please refer to the [youtube tutorial](https://www.youtube.com/watch?v=UCblW77Zw6g&t=96s) for guidance. 