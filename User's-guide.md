##### Table of Contents  
[Setup](#setup)  
[Remote Consoles](#remote-consoles)  
[Augmented Reality](#augmented-reality)  
[Dashboard](#dashboard)  
[Explanation of Dashboard](#explanation-of-dashboard)

## Setup
After successfully installing the application, you need to set the **connection details** up:

* **API URL**: http://host:port/ovirt-engine/api
* **Username**: name@domain - e.g. admin@internal
* **Password**: your password
<!--- * **Admin Privilege**: enable or disable the checkbox --->
* **Certificate Management**: download trusted certificate from the engine or supply your own

You can also set **optional settings**:

* **Poll Events**: leave checked if you want events in the main sync
* **Connection Notifications**: shows notification first time the connection is lost
* **Periodic Sync**: periodic sync when the device is online
* **Sync Interval**: interval in minutes
* **Max events polled<sup>1</sup>**: the maximum number of events polled in each main sync or on main events tab
* **Max events stored<sup>1</sup>**: the maximum number of events stored on a device

* **Events Search Query**: poll events for the search query. E.g. severity > warning, see [API 3.0 Documentation](https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Virtualization/3.0/html/Administration_Guide/Search_Appendix.html#Administration_Guide-Syntax_Search-Search_Events) for syntax.
* **Max VMs polled**: maximum number of VMs polled.  
* **VMs Search Query**: poll VMs for the search query. E.g. name = "production", see [API 3.0 Documentation](https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Virtualization/3.0/html/Administration_Guide/Search_Appendix.html#Administration_Guide-Syntax_Search-Search_VMs) for syntax.

**[1]**: max polled = max stored before moVirt 1.8 


## Remote Consoles

Follow these steps to connect to remote console:

##### VNC
* Install [bVNC](https://play.google.com/store/apps/details?id=com.iiordanov.freebVNC) from Google Play
* Start up VM and refresh it in moVirt
* Click Vnc Console button in VM's menu

##### SPICE
* Install [aSPICE](https://play.google.com/store/apps/details?id=com.iiordanov.freeaSPICE) from Google Play
* Start up VM and refresh it in moVirt
* Click Spice Console button in VM's menu

## Augmented Reality

You can use your smartphone/tablet camera to help managing your servers. Follow these steps to access augmented reality:

1. Generate Data Matrix codes for each host you running (this step will be simplified in future).
  * Open `http://host:port/ovirt-engine/api/hosts` in your browser and find host ID.  
    <img src = https://github.com/matobet/moVirt/blob/master/images/data_matrix_guide/Screenshot_1.jpg align="center">
  * Make data matrix codes with any online generator containing these IDs as a text (one code for each ID).  
    <img src = https://github.com/matobet/moVirt/blob/master/images/data_matrix_guide/Screenshot_2.jpg align="center">
2. Print and stick codes to physical servers.
3. Open Scan Codes option in moVirt and you are ready.  
    <img src = https://github.com/matobet/moVirt/blob/master/images/data_matrix_guide/movirt_AR.png align="center">

## Dashboard
Consists of
* **Physical Overview<sup>1</sup>**
  * **Overview<sup>1</sup>**: shows state of all entities
  * **Most Utilized Hosts<sup>1</sup>**: hosts sorted by cpu usage
  * **Physical Resources**:  shows utilization of all hosts and storage domains

* **Virtual Overview<sup>1</sup>**
  * **Overview<sup>1</sup>**: shows state of all entities
  * **Most Utilized Vms<sup>1</sup>**: vms sorted by cpu usage
  * **Running Vms**: shows utilization of running vms and all disks

**[1]**: only for tablets

**Notes**
* moVirt uses recently fetched data to compute the dashboard compared to the oVirt's webadmin which uses average over the last 5 minutes.
* Dashboard is affected by the settings, i.e. by the queries and by the number of vms/events downloaded

<img src="https://github.com/matobet/moVirt/blob/master/images/screenshots/dashboard.png" align="center">

<br/>

## Explanation of Dashboard

Both tablet and phone version include physical resources and running vms utilization. 

They will be described bellow.

| <img src = https://github.com/matobet/moVirt/blob/master/images/dashboard/physical.png> | <img src = https://github.com/matobet/moVirt/blob/master/images/dashboard/virtual.png> |
|:---:|:---:| 

### Physical Resources

#### Physical CPU

###### Z% Available od Y%
* Z = average cpu usage of all hosts
* Y = always 100%

###### X% (Allocated W%)
* X = overcommit; (up vm cores<sup>1</sup>) / (all physical cores<sup>3</sup>)
* W = (all vm cores<sup>2</sup>) / (all physical cores<sup>3</sup>)

###### V% Used
* V = Y - Z

[1]: Allocated cores of running Virtual Machines (with status UP)<br/>
[2]: Maximum number of cores that can be allocated to  all Virtual Machines<br/>
[3]: Physical cores of all Hosts 

<img src="https://github.com/matobet/moVirt/blob/master/images/dashboard/physical_cpu_donut.png" height="400px" align="center">

#### Physical Memory

###### Z Available od Y GiB
* Z = available memory of all hosts
* Y = total memory of all hosts

###### X% (Allocated W%) 
* X = overcommit; (all up vm total memory<sup>1</sup>) / (all physical memory<sup>3</sup>)
* W = (all vm total memory<sup>2</sup>) / (all physical memory<sup>3</sup>)

###### V GiB Used
* V = Y - Z

[1]: Total memory of running Virtual Machines (with status UP)<br/>
[2]: Total memory of all Virtual Machines<br/>
[3]: Total memory of all Hosts 

<img src="https://github.com/matobet/moVirt/blob/master/images/dashboard/physical_memory_donut.png" height="400px" align="center">


#### Physical Storage

###### Z Available od Y GiB
* Z = available space in all active Domains<sup>1</sup>
* Y = total space in all active Domains<sup>1</sup>

###### X GiB Used
* X = Y - Z

[1]: applies to Data Storage Domains with status ACTIVE

<img src="https://github.com/matobet/moVirt/blob/master/images/dashboard/physical_storage_donut.png" height="400px" align="center">

### Running Vms

#### VMs CPU

###### Z% Available od Y% 
* Z = average cpu usage of all  running vms<sup>1</sup>
* Y = always 100%

###### X% Used
* X = Y - Z

[1]: Virtual Machines with status UP

<img src="https://github.com/matobet/moVirt/blob/master/images/dashboard/virtual_cpu_donut.png" height="400px" align="center">

#### VMs Memory

###### Z Available od Y GiB
* Z = available memory of all running vms<sup>1</sup>
* Y = total memory of all running vms<sup>1</sup>

###### X GiB Used
* X = Y - Z

[1]: Virtual Machines with status UP

<img src="https://github.com/matobet/moVirt/blob/master/images/dashboard/virtual_memory_donut.png" height="400px" align="center">

#### VMs Storage

###### Z Available od Y GiB
* Z = available space of all Disks<sup>1</sup>
* Y = total space space of all Disks<sup>1</sup>

###### X GiB Used
* X = Y - Z

[1]: Does not include snapshots

<img src="https://github.com/matobet/moVirt/blob/master/images/dashboard/virtual_storage_donut.png" height="400px" align="center">
