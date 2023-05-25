Following is the steps necessary to deploy a Virtual Machine with vSphere through the webportal residing on [vCenter](https://vcenter0.dcp.spicelab.org). While the methods employed in this guide are meant to reflect the process strictly for vSphere, the same process can be followed in vCenter, though the specific modifications in the setup of the VM, such as the drive provisioning method and template OS, have slightly different methods of selection. 

This guide is also structured in such a way that assumes you've already gained access to the vSphere client, if this hasn't already been done, refer back to the [VMConsole Access Guide](). Once you have accessed the client, you can begin the following steps.

---

## How to Deploy a VM in vSphere

1. Navigate to the VM-Templates icon (second from the left) on the left side of the vSphere landing page as shown below:

2. Using the tree, navigate over to the proper directory where you want to keep your VM, create directories as necessary.

3. Select the directory in which you want your VM to reside, mouse over to the **ACTIONS** option to the right of the directory name in the middle of the screen.

4. Select **New Virtual Machine...**

5. Unless instructed otherwise, keep the default creation type, that being **