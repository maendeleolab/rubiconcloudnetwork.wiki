The infrastructure folder is a code package for creating resources.<br>
The labs can be deployed in your dev environments to experiment or evaluate a service.<br>
Cloud engineers can easily replicate infrastructures from a single command.<br>


Note: This is all subject to change. Make sure you always use "git pull" to get all the updates.<br>
```
.
├── __init__.py
├── delete_all_labs.py
├── delete_instances.py
├── delete_nat_gateways.py
├── resources
│   ├── __init__.py
│   ├── account_profiles.py
│   ├── delete_resources.py
│   ├── elastic_ip_template.py
│   ├── elastic_ips_api_calls.py
│   ├── endpoint_template.py
│   ├── endpoints_api_calls.py
│   ├── iam_api_calls.py
│   ├── iam_template.py
│   ├── instance_template.py
│   ├── instances_api_calls.py
│   ├── internet_gateways_api_calls.py
│   ├── nat_gateway_template.py
│   ├── nat_gateways_api_calls.py
│   ├── network_access_list_template.py
│   ├── network_access_lists_api_calls.py
│   ├── prefixlist_template.py
│   ├── prefixlists_api_calls.py
│   ├── route_tables_api_calls.py
│   ├── security_group_template.py
│   ├── security_groups_api_calls.py
│   ├── sts_api_calls.py
│   ├── sts_template.py
│   ├── subnets_api_calls.py
│   ├── test.py
│   ├── visibility.py
│   ├── vpc_peering_template.py
│   ├── vpc_peerings_api_calls.py
│   ├── vpc_template.py
│   └── vpcs_api_calls.py
|   |__ ......{truncated}..........
├── scripts.log
└── vpc_peering_lab.py
|__ ......{truncated}..........
```
The account_profiles.py is pretty slick and allows us to the run the scripts using multiple profiles and accounts.<br>
The files ending with "_api_calls.py" contain the reusable functions to make api calls specific to the resources.<br>
The ones ending with "_template.py" are used to define the resources. The scripts are located inside the infrastructure<br>
folder to deploy and delete networks depending on the use case.

Available:
- Intra region VPC Peering lab [X] - Week 3, 2024
- VPC flow logs [X] - Week 4, 2024
- IPV6 PrivateLink Lab [X] - Week  6, 2024

To do list (In any order):
- Transit Gateway lab with Multicast []
- Transit Gateway lab with connect attachments []
- Transit Gateway lab with peering []
- Transit Gateway lab with Network Firewall []
- ELB labs (PrivateLink and Gateway Load balancer)
- EKS lab []
- BGP lab []
- VPN lab []
- Client VPN lab []
- Verified Access lab (Zero trust) []
- S3 Static web site lab []
- IAM lab []
- RDS lab []
- CloudWan lab []
- Network Performance lab []
- VPC Traffic Mirroring []
- Multiple accounts lab [] 
- VPC sharing lab []
- IPV6 Egress Only Internet Gateway []

Below is the eagle eye view of basic network dependencies.

![](https://github.com/maendeleolab/maendeleolab/blob/main/images/building%20blocks.png)