![PCPVisual](https://github.com/UMCST/SPICE-user-info/assets/105980221/9296f2e2-f492-4f92-9320-0d86a43430f0)
\* Visual representation of the layout of the Public Cloud Platform (PCP) 

<a href="https://user-images.githubusercontent.com/105980221/240686370-9296f2e2-f492-4f92-9320-0d86a43430f0.png" target="_blank">Link to Full Resolution Image</a>

# What is the purpose of the PCP
As it's name suggest, the PCP is comprised of the cloud-based infrastructure currently employed by the SPICE project. 
All of this infrastructure is strictly service-oriented on the basis of both internal services as well as those made available to clients of the organization. 

In terms of cloud-based virtual machines being employed by the project, these are based in AWS and [ACG](https://acg.maine.edu/) as of now, each of which providing different services to the project. AWS is primarily geared towards "Rapidly Scalable Temporary Cloud Infrastructure Deployment" which is primarily utilized in service to the University of Maine Cybersecurity Team for educational labs and practice competitions that last no more than a couple of days. On the other hand, ACG is used for permanent infrastructure for hosting of services internal to SPICE such as our logging and monitoring infrastructure.

The last sector of the PCP is responsible for managing DNS for the .spicelab.org domain and all of its sub-domains, the biggest ones being the [maps](https://github.com/UMCST/SPICE-user-info/wiki/SPICE-%7C-MAP-Mobile-Access-Platform) and the [dcp](https://github.com/UMCST/SPICE-user-info/wiki/SPICE-%7C-DCP-Data-Center-Platform). This is being managed with Microsoft Azure and is notably the only function of Azure that the SPICE project currently employs. 
 