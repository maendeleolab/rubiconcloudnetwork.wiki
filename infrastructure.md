infrastructure folder is a code package for creating ec2 service resources.<br>
The labs can be deployed in your dev environments to experiment or evaluate a design.<br>
Cloud engineers can easily replicate infrastructures from a single command.<br>


Note: This is all subject to change. Make sure you always use "git pull" to get all the updates.<br>
```
.
├── __init__.py
├── network_resources
│   ├── __init__.py
│   ├── __pycache__
│   │   ├── __init__.cpython-38.pyc
│   │   ├── account_profiles.cpython-38.pyc
│   │   ├── internet_gateways_api_calls.cpython-38.pyc
│   │   ├── route_tables_api_calls.cpython-38.pyc
│   │   ├── subnets_api_calls.cpython-38.pyc
│   │   ├── vpc_template.cpython-38.pyc
│   │   └── vpcs_api_calls.cpython-38.pyc
│   ├── account_profiles.py
│   ├── delete_resources.py
│   ├── elastic_ip_template.py
│   ├── elastic_ips_api_calls.py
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
│   ├── subnets_api_calls.py
│   ├── vpc_peerings_api_calls.py
│   ├── vpc_template.py
│   └── vpcs_api_calls.py
└── vpc_peering_lab.py
```
The account_profiles.py is pretty slick and allows us to the run the scripts using multiple profiles and accounts.
The files ending with "_api_calls.py" contain the reusable functions to make api calls specific to the resources.
The ones ending with "_template.py" are used to define the resources. The files ending with "_lab.py" are the scripts
used to deploy infrastructures depending on the use case.

Use the following commands to try.
```
# From rubiconcloudnetwork folder access the
# infrastructure folder
cd infrastructure
# The command deploys the VPC peering lab (Very first lab!)
python3 vpc_peering_lab.py
# The command deletes all the resources created
python3 delete_all_labs.py
```

![](https://github.com/maendeleolab/maendeleolab/blob/main/images/building%20blocks.png)