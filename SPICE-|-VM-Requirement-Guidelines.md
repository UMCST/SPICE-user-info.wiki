This guide will outline the basic requirements of any virtual machine host spun up for lab or practice infrastructure based on both the operating system as well as the services running on the host. When setting up hosts, make sure that you are referring back to the [OS Spin-Up Guide]() to make sure that you are setting everything up properly.

## Linux
Though there are numerous distros to choose from that we utilize for various contexts, any distros running on Redhat, Debian, BSD, etc. have pretty similar hardware requirements, though these vary based on configuration.

Non-headless (VDIs)

Processor #: **1**

Core Count #: **1**

Hard Disk: **16 GB** (This could realistically be lower if _absolutely_ necessary)

Headless (Typically any other service-oriented host)

Gateway (VyOS, pfSense, etc.)

Processor #: **2**

Core Count #: **2**

Hard Disk: **16 GB** (Assuming either logging isn't being done or is being forwarded to a separate host)







# Docker 