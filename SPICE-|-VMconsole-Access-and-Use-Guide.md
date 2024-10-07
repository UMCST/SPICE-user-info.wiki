# VMware software:
In order to access the SPICE VMconsole, VMware Workstation Pro or VMware Fusion Pro are required(NOTE: "player" versions will not allow connection to vmconsole). 

This software is available at no cost for personal and educational use. There are two methods to acquire the software:
a) Use the publicly available process to download VMware software via a Broadcom Support Account you will need to create
https://www.vmware.com/products/desktop-hypervisor/workstation-and-fusion

b) Download the applicable installer for your operating system from the SPICE software repository:
https://drive.google.com/drive/folders/1-ReNjV5RMp7irRjJJ_T8_ulpjm2Ryn59?usp=drive_link

Software can be downloaded at [vmware.com](https://www.vmware.com/), and academic-use licensing can be acquired at no cost for students and staff of UMaine via UM-ACSEC's VMware Academic Program(VMAP) Subscription. Access to UM-ACSEC's VMAP may be requested via um.spicelab@maine.edu

# Access:
Note: In order to connect to the SPICE VMconsole, your network connection must meet one of the following conditions.
1. If on-campus you must meet one of the following conditions:
   - Connected to Eduroam wireless
   - Have a hardline connection to the UMaine System Network (Ethernet)
2. If off-campus(or connected to a residence hall network) you must be connected to the UMS Remote Access VPN
   - For help in getting set up with the VPN, refer to [the UMaine IT support guide](https://tdx.maine.edu/TDClient/2624/Portal/KB/ArticleDet?ID=134619)

---

Once one of these conditions is met, access to the SPICE VMconsole should be available. You can access the VMConsole via
VMware Workstation Pro (Windows, Linux) or VMware Fusion Pro (Apple) with the following steps:
1: Go to File > Connect to Server...
<div>
    <img src="https://user-images.githubusercontent.com/105980221/193833285-e0e040cc-9361-46c2-b375-a213b2ffb355.png" width="300" height="175">
</div>

2: Enter the server name: **vmconsole.edcp.spicelab.org** followed by your AD username and password in their respective fields

<div>
    <img src="https://user-images.githubusercontent.com/105980221/193833283-5310e2e8-aa45-46e1-ae9f-7ee30e62a139.png" width="300" height="150">
</div>
   - If met with a certificate warning, select "don't show", and then "continue"

   - A successful connection should look like this:
<div>
    <img src="https://user-images.githubusercontent.com/105980221/197819196-04039e81-865e-40d4-a385-60f5167c9aa9.png" width="500" height="300">
</div>


# Tips:
- To copy text into a virtual machine, select the field you want to enter text into on the VM, then use Edit > Paste 