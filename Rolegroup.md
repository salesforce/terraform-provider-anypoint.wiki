## Introduction
In Anypoint platform, rolegroups are roles. In short, rolegroups contain roles (the permissions). There's a set of predefined roles that cannot be updated and from which you can pick and choose. You cannot create your own roles. Instead you can assign a role to a role group, in this case we talk about `rolegroup-role`.

## Resource
Following are the supported parameters for creating a `rolegroup` Resource:

| **Parameter** | **Description**     | **Required**  | **Updatable** |
|:--------------|:--------------------|:--------------|:--------------|
| org_id         | the organization id              | yes | no (forces new)
| name           | the name of the rolegroup        | yes | yes |
| description    | the description of the rolegroup | no  | yes |
| external_names | the external names for the role, can only be set when an IDP is configured with the platform BG | no | yes | 


```terraform
resource "anypoint_rolegroup" "rg" {
  org_id = "YOUR_ORG_ID"
  name = "YOUR_ROLEGROUP_NAME"
  description = "YOUR_ROLEGROUP_DESCRIPTION"
  external_names = tolist(["VAL1", "VAL2" ...])
}
```


## Data Source
List of Rolegroups data sources

<details>
<summary>anypoint_rolegroup</summary>
<p>

To get a specific rolegroup 

Following is a list of available parameters to use this data source: 
</p>

| **Parameter** | **Description** |
|:--------------|:-----------------|
| org_id        | the organisation's id |
| role_group_id | the rolegroup id      |


**Example**
```terraform
data "anypoint_rolegroup" "rolegroup" {
  org_id = "mmazera-axxxx-xxaza-xxazer"
  role_group_id = "00dc3850-1e83-4b3b-918b-86aa646aezaa"
}

output "rolegroup" {
  value = data.anypoint_rolegroup.rolegroup
}
```
**Result**
```terraform
Outputs:

rolegroup = {
  "created_at" = "2021-06-07T15:18:13.314Z"
  "description" = tostring(null)
  "editable" = true
  "external_names" = tolist([])
  "id" = "00dc3850-1e83-4b3b-918b-86aa646e0daf"
  "name" = "Test"
  "org_id" = "aa1f55d6-213d-4f60-845c-207286484cd1"
  "role_group_id" = "00dc3850-1e83-4b3b-918b-86aa646e0daf"
  "updated_at" = "2021-07-12T08:35:00.672Z"
}

```

----
</details>


<details>
<summary>anypoint_rolegroups</summary>
<p>

To get all available rolegroups in your organisation 

Following is a list of available parameters to use this data source: 
</p>

| **Parameter** | **Description** |
|:--------------|:-----------------|
| org_id        | the organisation's id |


**Example**
```terraform
data "anypoint_rolegroups" "rolegroups" {
  org_id = "mmazera-axxxx-xxaza-xxazer"
}

output "rolegroups" {
  value = data.anypoint_rolegroups.rolegroups
}
```
**Result**
```terraform
Outputs:

rolegroups = {
  "id" = "1626080332"
  "org_id" = "aa1f55d6-213d-4f60-845c-207286484cd1"
  "role_groups" = tolist([
    {
      "created_at" = "2021-03-05T14:06:52.976Z"
      "description" = "API Creators"
      "editable" = false
      "external_names" = tolist([])
      "name" = "API Creators"
      "org_id" = "aa1f55d6-213d-4f60-845c-207286484cd1"
      "role_group_id" = "a1a8b488-1e48-44ac-ba40-d53f518808af"
      "updated_at" = "2021-03-05T14:06:52.976Z"
      "user_count" = 1
    },
    {
      "created_at" = "2021-06-04T09:13:41.808Z"
      "description" = "API Test"
      "editable" = true
      "external_names" = tolist([])
      "name" = "API Test"
      "org_id" = "aa1f55d6-213d-4f60-845c-207286484cd1"
      "role_group_id" = "9a971a86-6832-4ca4-8f26-61125632dbdc"
      "updated_at" = "2021-06-04T09:13:41.808Z"
      "user_count" = 0
    },
    {
      "created_at" = "2021-03-05T14:06:52.976Z"
      "description" = "Owner of all API versions in the organization"
      "editable" = false
      "external_names" = tolist([])
      "name" = "API Versions Owner"
      "org_id" = "aa1f55d6-213d-4f60-845c-207286484cd1"
      "role_group_id" = "c12b8865-f919-4967-85f0-114ab2fd8b22"
      "updated_at" = "2021-03-05T14:06:52.976Z"
      "user_count" = 1
    },
    ...
    {
      "created_at" = "2021-06-07T15:18:13.314Z"
      "description" = "API Test, this is a nice description"
      "editable" = true
      "external_names" = tolist([])
      "name" = "Test"
      "org_id" = "aa1f55d6-213d-4f60-845c-207286484cd1"
      "role_group_id" = "00dc3850-1e83-4b3b-918b-86aa646e0daf"
      "updated_at" = "2021-07-12T08:35:00.672Z"
      "user_count" = 0
    },
  ])
  "total" = 22
}

```

----
</details>
