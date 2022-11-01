**Note:** As the Public Cloud Platform(PCP) is actively changing as new services and hosts are introduced, the various methods of access outlined in this guide are subject to change. For SPICE contributors who find themselves working on the PCP: If any changes are made to any part of the PCP, please return to this guide and add/update the steps for any new or altered methods of access.

General Guidelines:
1. Unless you have special permissions through the AWS Console, you have to go through Garlic/Juniper(Jumpbox) to access the PCP
   - **Juniper** `ssh spiceadmin@juniper.emapa.spicelab.org -p 2222` 
   - **Garlic** `ssh spiceadmin@garlic.edcp.spicelab.org -p 2222`

## Hosts that you only need to go through a jumpbox for ##
- ACG Wazuh Elastic (wz-elastic0.epcp.spicelab.org)
- ACG Wazuh Manager (wz-manager0.epcp.spicelab.org)
- ACG Jump (acgjump.spice.um.maine.edu)
- Terraform2 (terraform2.epcp.spicelab.org)

## Hosts that require special processes ##
- Elastic Host (elastic.epcp.spicelab.org)
- Wazuh Host (kibana.epcp.spicelab.org)

Steps to access these hosts:
1. Using a jumpbox, get into the terraform2 host
2. Change your working directory to the ssh directory using `cd ~/.ssh`
3. Using `ls` you should be able to see the **provisioner0** key
4. Then ssh into one of the hosts using `ssh ubuntu@<elastic/kibana>.epcp.spicelab.org -i provisioner0`
