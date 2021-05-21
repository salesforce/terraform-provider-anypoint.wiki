# VPC

## Resource

Following are the supported parameters for creating a VPC Resource:

| **Parameter** | **Description**     | **Required**  | **Updatable** |
|:--------------|:--------------------|:--------------|:--------------|
| name      | The VPC name.           | Yes | Yes.    |
| region    | The VPC's Region.       | Yes |  Yes, **Forces Recreation** |
| owner_id  | The VPC owner's id      | Yes | Yes. **Forces Recreation** |
| orgid     | The VPC organisation id | Yes | Yes. **Forces Recreation** |
| cidr_block | The VPC CIDR Block     | Yes | Yes. **Forces Recreation** |
| internal_dns_servers | List of DNS servers | No | Yes |
| internal_dns_special_domains | List of DNS special Domains to be resolved using previous dns servers | No | Yes |
| is_default                   | Make the VPC default. | No. Default to False | Yes |
| associated_environments      | List of environment ids associated to the VPC | No | Yes. |
| shared_with                  | List of shared with. | No | Yes |
| firewall_rules               | List of firewall rules | No | Yes | 
| vpc_routes                   | List of VPC routes     | No | Yes |

```terraform
resource "anypoint_vpc" "avpc" {
  name = "myAwesomeVPC"
  region = "us-east-2"
  owner_id = ""
  cidr_block = "192.168.0.0/24"
  internal_dns_servers = []
  internal_dns_special_domains = []
  is_default = true
  associated_environments = []
  shared_with = []
  firewall_rules = [{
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
  }]
  vpc_routes = [
    {
      "cidr" = "10.0.0.0/20"
      "next_hop" = "Local"
    },
    {
      "cidr" = "0.0.0.0/0"
      "next_hop" = "Internet Gateway"
    },
  ]
}
```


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
| orgid         | The organisation id |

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
<p>

To get a specific VPC in a given organisation (business group). 

Following is a list of available parameters to use this data source: 
</p>

| **Parameter** | **Description** |
|:--------------|:-----------------|
| orgid         | The organisation id |
| id            | The VPC Id |


**Example**
```terraform
 data "anypoint_vpc" "myvpc" {
   orgid = "YOUR_ORG_ID"
   id = "YOUR_VPC_ID"
 }
 output "vpc" {
   value = data.anypoint_vpc.myvpc
 }
```
**Result**
```terraform
Apply complete! Resources: 0 added, 0 changed, 0 destroyed.

Outputs:

vpc = {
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
  "orgid" = "aa1f55d6-213d-4f60-845c-207286484cd1"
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
}
```
---
</details>