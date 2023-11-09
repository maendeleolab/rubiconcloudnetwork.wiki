Currently writing reusable Python codes to deploy the networking prerequisites.<br>
VPC, subnets, route tables, Internet gateway, prefix-list and ect... (Non billable resources)

This is the content of the network_prerequisites folder.<br> 
These are the required network resources we will need to develop our infrastructure.<br>
Below is what I have managed to develop so far.<br>

Note: This is all subject to change. Make sure you always use "git pull" to get all the updates.<br>
```
├── account_profiles.py
├── delete_resources.py
├── internet_gateways_api_calls.py
├── network_access_lists_api_calls.py
├── prefixlist_template.py
├── prefixlists_api_calls.py
├── route_tables_api_calls.py
├── security_groups_api_calls.py
├── subnets_api_calls.py
├── vpcs_api_calls.py
└── vpc_template.py
```
The account_profiles.py is pretty slick and allows us to the run the scripts using multiple profiles and accounts.
The files ending with "_api_calls.py" contain the reusable functions to make api calls specific to the resources.
The ones ending with "_template.py" are the executable scripts to deploy resources.

Use the following commands to test the scripts.
```
# From rubiconcloudnetwork folder access the
# network_prerequisites folder
cd network_prerequisites 
# The command deploys your VPC, subnets, route tables
python3 vpc_template.py
# The comamnd deploys prefix-lists
python3 prefixlist_template.py
# The command deletes all the resources created
# with the scripts above
python3 delete_resources.py
```

![](https://github.com/maendeleolab/maendeleolab/blob/main/images/building%20blocks.png)