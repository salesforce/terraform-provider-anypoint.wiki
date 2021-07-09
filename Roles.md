## Introduction
In Anypoint platform, roles are permissions. There's a set of predefined roles that cannot be updated and from which you can pick and choose. You cannot create your own roles. Instead you can assign a role to a role group, in this case we talk about `rolegroup-role`.

## Resource
Following are the supported parameters for creating a `rolegroup-roles` Resource:

| **Parameter** | **Description**     | **Required**  | **Updatable** |
|:--------------|:--------------------|:--------------|:--------------|
| role_group_id | the role group you wish to add roles to | yes | no (forces new) |
| org_id        | the organization id                     | yes          | no (forces new)
| roles         | the role you wish to assign to the role group, you can repeat the block as many times as you need (for each role assigned) | yes | no (forces new) |


```terraform
resource "anypoint_rolegroup_roles" "assignedRoles" {
  role_group_id = "YOUR_ROLE_GROUP_ID"
  org_id = "YOUR_ORG_ID"
  roles {
    role_id = "THE_ROLE_ID_TO_ASSIGN_1"
  }
  roles {
    role_id = "THE_ROLE_ID_TO_ASSIGN_2"
  }
  roles {
    role_id = "THE_ROLE_ID_TO_ASSIGN_3"
  }
  ...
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