**Note:** As the Public Cloud Platform(PCP) is actively changing as new services and hosts are introduced, the various methods of access outlined in this guide are subject to change. For SPICE contributors who find themselves working on the PCP: If any changes are made to any part of the PCP, please return to this guide and add/update the steps for any new or altered methods of access.

General Guidelines:
1. Unless you have special permissions through the AWS Console, you have to go through a jumpbox to access the PCP
(All domain names are under the assumption that you are either on the school network or using the UMaine remote access VPN. If you are using the Admin VPN, for example, these domain names and methods of access will change accordingly. Please refer to ... to see how these changes work.)
   - **Juniper** `ssh spiceadmin@juniper.emapa.spicelab.org -p 2222` 
   - **Garlic** `ssh spiceadmin@garlic.edcp.spicelab.org -p 2222`
   - **ACGJump0** `ssh spiceadmin@acgjump0.spice.um.maine.edu`

## Hosts that you need to go through a jumpbox to access ##
- Through ACGJump0
   - ACG Wazuh Elastic (wz-elastic0.epcp.spicelab.org)
   - ACG Wazuh Manager (wz-manager0.epcp.spicelab.org)
- Through Juniper or Garlic
   - Terraform2 (terraform2.epcp.spicelab.org)

When it comes to accessing to accessing the Azure web-console. The steps to do so follow:
1. Head over to [azure.microsoft.com](https://azure.microsoft.com/en-us/)
2. Sign In with the button found in the top right of the landing page with your University of Maine credentials
3. Once logged in, select your profile in the top right of the screen and press the "Switch Directory" option
4. You should see both "University of Maine System" and "UM-CSEC" under the All Directories section.
5. Select the "Switch" button alongside the "UM-CSEC" entry
6. You should now find yourself in the new directory
   - To verify this, mouse back over to the "Switch Directory" button under your profile, you should now see that UM-CSEC is your current directory.