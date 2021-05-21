# VPC

## Resource


## Data Source
List of VPC data sources

<details>
<summary>anypoint_vpcs</summary>
<p>

To get a list of available VPCs in a given organisation (business group). 

Following is a list of available parameters to use this data source: 
</p>

| **Parameter** | **Description** |
|:--------------|:-----------------|
| orgid         | the organisation id |

**Example**
```terraform
 data "anypoint_vpcs" "all" {
   orgid = "YOUR_ORG_ID"
 }
 output "all" {
   value = data.anypoint_vpcs.all
 }
```
**Result**
```terraform
Outputs:

all = {
  "id" = "1621588233"
  "orgid" = "xxxxx-xxxxxx-xxxx-xxx-xxxxxx"
  "vpcs" = tolist([
    {
      "associated_environments" = tolist([])
      "cidr_block" = "10.0.0.0/20"
      "firewall_rules" = tolist([
        {
          "cidr_block" = "0.0.0.0/0"
          "from_port" = 8081
          "protocol" = "tcp"
          "to_port" = 8082
        },
        {
          "cidr_block" = "10.0.0.0/20"
          "from_port" = 8091
          "protocol" = "tcp"
          "to_port" = 8092
        },
      ])
      "id" = "vpc-048f6d04121776362"
      "internal_dns_servers" = tolist([])
      "internal_dns_special_domains" = tolist([])
      "is_default" = false
      "name" = "myAwesomeVPC_sab_test"
      "owner_id" = "aa1f55d6-213d-4f60-845c-207286484cd1"
      "region" = "us-east-1"
      "shared_with" = tolist([])
      "vpc_routes" = tolist([
        {
          "cidr" = "10.0.0.0/20"
          "next_hop" = "Local"
        },
        {
          "cidr" = "0.0.0.0/0"
          "next_hop" = "Internet Gateway"
        },
      ])
    },
  ])
}
```

----
</details>

<details>
<summary>anypoint_vpc</summary>



---
</details>