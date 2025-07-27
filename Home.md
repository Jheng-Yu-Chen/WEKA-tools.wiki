# Terraform Parameter Reference

This document provides a reference for supported parameters based on `terraform.tfvars`.

Only parameters used in `terraform.tfvars` are listed here.

* **Parameter Name:** `enable_ipv6`
  - **Format:** `bool`
  - **Description:** Enable OCI Subnet IPv6 CIDR block
  - **Default Value:** `false`
  - **Required:** Optional

* **Parameter Name:** `weka_backend_source_id`
  - **Format:** `string`
  - **Description:** OCI ID of the image indicating the OS you want to run
  - **Default Value:** *(none)*
  - **Required:** Required

* **Parameter Name:** `rewrite_ssh_host_keys`
  - **Format:** `bool`
  - **Description:** Should we overwrite all ssh host keys on hosts to make them \
  - **Default Value:** *(none)*
  - **Required:** Required

* **Parameter Name:** `trusted_source_cidrs`
  - **Format:** `list(string)`
  - **Description:** Allow traffic from these networks
  - **Default Value:** *(none)*
  - **Required:** Required

* **Parameter Name:** `trusted_source_cidrs_ipv6`
  - **Format:** `list(string)`
  - **Description:** Allow traffic from these networks
  - **Default Value:** *(none)*
  - **Required:** Required

* **Parameter Name:** `weka_url`
  - **Format:** `string`
  - **Description:** The full curl-friendly string (including token) to download weka
  - **Default Value:** *(none)*
  - **Required:** Required

* **Parameter Name:** `preferred_admin_password`
  - **Format:** `string`
  - **Description:** The password to set on Windows (if using) opc and Administrator accounts, all AD accounts, and Weka admin. Must include uppercase, lowercase, digit, special character, and be at least 10 characters long.
  - **Default Value:** *(none)*
  - **Required:** Required

* **Parameter Name:** `install_weka`
  - **Format:** `bool`
  - **Description:** Do you want to download and install weka
  - **Default Value:** `true`
  - **Required:** Optional

* **Parameter Name:** `start_io`
  - **Format:** `bool`
  - **Description:** Do you want to run weka cluster start-io post-build (which initialises Weka buckets)?
  - **Default Value:** `true`
  - **Required:** Optional

* **Parameter Name:** `configure_active_directory`
  - **Format:** `bool`
  - **Description:** Do you want Windows AD server
  - **Default Value:** `false`
  - **Required:** Optional

* **Parameter Name:** `join_to_active_directory`
  - **Format:** `bool`
  - **Description:** Do you want to join Weka to AD?
  - **Default Value:** `false`
  - **Required:** Optional

* **Parameter Name:** `create_frontend_containers`
  - **Format:** `bool`
  - **Description:** Should the backends have frontend containers created for mounting filesystems or running protocols?
  - **Default Value:** `false`
  - **Required:** Optional

* **Parameter Name:** `configure_ad_example_users`
  - **Format:** `bool`
  - **Description:** Do you want to create e.g. test.user1 etc?
  - **Default Value:** `false`
  - **Required:** Optional

* **Parameter Name:** `compartment_id`
  - **Format:** `string`
  - **Description:** OCI ID of the compartment in which you want to run this infrastructure
  - **Default Value:** *(none)*
  - **Required:** Required

* **Parameter Name:** `availability_domain`
  - **Format:** `string`
  - **Description:** OCI name of the availability domain in which you want to run this infrastructure
  - **Default Value:** `"pmNO:EU-FRANKFURT-1-AD-3"`
  - **Required:** Optional

* **Parameter Name:** `ssh_authorized_keys`
  - **Format:** `string`
  - **Description:** A newline-separated list of ssh pubkeys that are permitted to login
  - **Default Value:** *(none)*
  - **Required:** Required

* **Parameter Name:** `number_of_backends`
  - **Format:** `number`
  - **Description:** How large a cluster to create
  - **Default Value:** *(none)*
  - **Required:** Required

* **Parameter Name:** `nics_per_backend`
  - **Format:** `number`
  - **Description:** How many NICs
  - **Default Value:** *(none)*
  - **Required:** Required

* **Parameter Name:** `data_volume_size`
  - **Format:** `number`
  - **Description:** How large (in GBytes) each data disk should be
  - **Default Value:** *(none)*
  - **Required:** Required

* **Parameter Name:** `data_volumes_per_backend`
  - **Format:** `number`
  - **Description:** How many data disks each backend gets
  - **Default Value:** *(none)*
  - **Required:** Required

* **Parameter Name:** `vpus_per_gb`
  - **Format:** `number`
  - **Description:** How many performance units (how fast) for each GByte of storage
  - **Default Value:** *(none)*
  - **Required:** Required

* **Parameter Name:** `allow_gui`
  - **Format:** `bool`
  - **Description:** Do you want to open GUI access?
  - **Default Value:** `true`
  - **Required:** Optional

* **Parameter Name:** `ssh_private_key`
  - **Format:** `string`
  - **Description:** SSH private key path
  - **Default Value:** `""`
  - **Required:** Optional

* **Parameter Name:** `number_of_clients`
  - **Format:** `number`
  - **Description:** How many clients to create
  - **Default Value:** `1`
  - **Required:** Optional

* **Parameter Name:** `nics_per_client`
  - **Format:** `number`
  - **Description:** How many NICs for client
  - **Default Value:** `1`
  - **Required:** Optional

* **Parameter Name:** `weka_client_source_id`
  - **Format:** `string`
  - **Description:** OCI ID of the image indicating the OS you want to run
  - **Default Value:** *(none)*
  - **Required:** Required

* **Parameter Name:** `set_default_fs`
  - **Format:** `bool`
  - **Description:** Set the default filesystem which will use the full available capacity
  - **Default Value:** `true`
  - **Required:** Optional

* **Parameter Name:** `cluster_name`
  - **Format:** `string`
  - **Description:** The cluster name.
  - **Default Value:** `"weka"`
  - **Required:** Optional

* **Parameter Name:** `install_k8s`
  - **Format:** `bool`
  - **Description:** Do you want to deploy kubernetes
  - **Default Value:** `"false"`
  - **Required:** Optional

* **Parameter Name:** `install_weka_operator`
  - **Format:** `bool`
  - **Description:** Do you want to deploy Weka operator
  - **Default Value:** `"false"`
  - **Required:** Optional

* **Parameter Name:** `weka_operator_version`
  - **Format:** `string`
  - **Description:** The Weka operator version
  - **Default Value:** `"1.7.2"`
  - **Required:** Optional

* **Parameter Name:** `k8s_version`
  - **Format:** `string`
  - **Description:** The kubernetes verion
  - **Default Value:** `"1.33"`
  - **Required:** Optional

* **Parameter Name:** `weka_operator_image`
  - **Format:** `string`
  - **Description:** The Weka operator image download url
  - **Default Value:** `""`
  - **Required:** Optional

* **Parameter Name:** `quay_username`
  - **Format:** `string`
  - **Description:** The quay.io username
  - **Default Value:** `"weka.io+weka_oc"`
  - **Required:** Optional

* **Parameter Name:** `quay_password`
  - **Format:** `string`
  - **Description:** The quay.io password
  - **Default Value:** `"KRZUQPGKVZE4ITYNH85GGVCGQU5MLM06STB5PKI5OPVRK7F53E7PX3LUZ5IN88I9"`
  - **Required:** Optional

* **Parameter Name:** `quay_secret_key`
  - **Format:** `string`
  - **Description:** The quay.io secret_key
  - **Default Value:** `"quay-io-robot-secret"`
  - **Required:** Optional

* **Parameter Name:** `protection_level`
  - **Format:** `number`
  - **Description:** Cluster data protection level.
  - **Default Value:** `2`
  - **Required:** Optional

* **Parameter Name:** `stripe_width`
  - **Format:** `number`
  - **Description:** Data protection level - Stripe width
  - **Default Value:** `3`
  - **Required:** Optional

* **Parameter Name:** `hotspare`
  - **Format:** `number`
  - **Description:** Number of hotspares to set on weka cluster.
  - **Default Value:** `1`
  - **Required:** Optional