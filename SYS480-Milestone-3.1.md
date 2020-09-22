---
# **`Milestone 3.1`**
---
### `Mounting Windows Server 2019 ISO`
---
##### To mount the ISO, follow the same process explained in Milestone 1 underneath [the 'Configure Datastores' section](https://github.com/benjaminfretz98/SYS480/wiki/SYS480-Milestone-1#configure-datastores), but this time select the iso named `SW_DVD9_Win_Server_STD_CORE_2019_1909.4_64Bit_English_DC_STD_MLF_-2_X22-29752`.
##### *Note - do not actually create any new datastores, only refer to the part covering the uploading of isos. *
---
### `Deploying Windows VM
---
##### Click 'Virtual Machines' in the Navigator column, then 'Create / Register VM'. This will be deployed with similar settings to those in milestone 1 when the VyOS and Ubuntu boxes were deployed. 
##### I used the same name as in the documentation, `server-2019-gui`, 
##### I used computability of `ESXi 6.5`, decided by choosing the previous version than what I currently have installed (ESXi 6.7), 
##### the Guest OS family is `Windows`, and 
##### the Guest OS version is `Microsoft Windows Server 2016 or later (64-bit)`. 