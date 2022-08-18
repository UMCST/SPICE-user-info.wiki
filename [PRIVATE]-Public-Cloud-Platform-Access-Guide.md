**Note:** This is the easiest current method being used to access the various PCP instances and the method is subject to change. In fact, this method is generally considered a security risk and not an intended access method and will likely be altered in the coming months. Therefore, as a note to SPICE contributors, ensure that this page is updated to reflect the newest method of accessing instances in the PCP.

1. SSH into either: 
   - **Juniper** `ssh spiceadmin@juniper.emapa.spicelab.org -p 2222` 
   - **Garlic** `ssh spiceadmin@garlic.edcp.spicelab.org -p 2222`
2. SSH into terraform2 `ssh spiceadmin@terraform2.epcp.spicelab.org`
3. Access the root user using `sudo su` and then `su ubuntu`
4. Situate yourself in the .ssh directory with `cd ~/.ssh` and then `ls`
   - You should be able to observe the provisioner0 key in this directory
5. SSH into either instance using the following commands:
   - **Wazuh** `ssh ubuntu@kibana.epcp.spicelab.org -i provisioner0`
   - **Elastic** `ssh ubuntu@elastic.epcp.spicelab.org -i provisioner0`