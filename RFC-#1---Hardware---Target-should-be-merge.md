## New hardware data structure

``The following is going to be the new structure of target:``  
``{``  
   ``"id": "fde7c87c-d154-447e-9fce-7eb7bdec90c0",``  
   ``"dhcp": {``  
     ``"mac": "00:00:00:00:00:00", // MAC address for lookup0``  
     ``"ip": "172.16.1.35/31",     // IP to hand out``  
     ``"hostname": "server001",    // hostname (optional, no default)``  
     ``"lease_time": 86400,        // expiration in secs (optional, default: 86400)``  
     ``"name_servers": [ .. ],     // DNS servers (optional, no default)``  
     ``"time_servers": [ .. ],     // NTP servers (optional, no default)``  
     ``"gateway": "192.168.1.1"    // gateway address (optional? no default)``  
     ``"arch": <string> 	      //  Architecture of machine``  
     ``"uefi": <bool>``  
   ``},``  
   ``"netboot": {``  
     ``"allow_pxe": <bool>,``  
     ``"allow_workflow": <bool>,     ``  
     ``"ipxe": {``  
       ``"url": "http://<url>/menu.ipxe",``  
       ``"contents": "#!ipxe"``  
     ``},``  
     ``"bootstrapper": {``  
       ``"kernel": "http://<url-to>/kernel",``  
       ``"initrd": "http://<url-to>/initrd",``  
       ``"os": "http://<url-to>/osie"``  
     ``}``  
   ``},``  
   ``"network": [{``  
     ``"dhcp": {``  
       ``// any global "dhcp" settings can be overridden here``  
     ``},``  
     ``"netboot": {``  
       ``// any global "netboot" settings can be overridden here``  
     ``}``  
   ``}],``  
   ``"metadata": {``  
     ``"state" : <string> // state of the hardware``  
     ``"bonding_mode" : <int> ``  
     ``"manufacturer" : {``  
        ``"id": <string>, ``  
        ``"slug": <string>``  
     ``}``  
     ``"instance": { ... },       // Described in below Instance table``  
     ``"custom": { ``  
        ``"preinstalled_operating_system_version: {...},  // Described in below OperatingSystem table``  
        ``"private_subnets": [<string>] ``  
     ``},``  
     ``"facility": {``  
        ``"plan_slug": <string>, ``  
        ``"plan_version_slug": <string>,  ``  
        ``"facility_code":<string> ``  
     ``}``  
   ``}``  
``}``  

## What if the hardware has multiple devices? (TBD)
This is in reference to the comments here. If a hardware has multiple devices we need store details (like MAC, IP, network etc.) for each device. Meaning, a target/hardware should be a list Device that holds all required details. 

## Creating a target
Not Requireds

## Template 
Since the structure of a target has changed, the way it is consumed in a template will also change. Current usage is like:    
`worker: "{{index .Targets "machine1" "mac_addr"}}"`  

With the new structure there are following it can be changed to:  
`worker: "{{index .Hardware “device-1”}}"`  

## Workflow 
Currently a workflow is being created using the target as per the following command:  
	`tink workflow create -t temp-id -r target-id`

After the removal of target workflow will be  created with the help of hardware-id as per the following command:  
         `tink workflow create -t temp-id -r ‘{“hardware”: {“device-1”: “mac”, “device-2”: “mac”}}’`

Note: This will also work if a hardware has multiple devices. 


`tink workflow create -t temp-id `  
   `Task:`  
        `HW-ID: `  
	`MAC/IP: `  

### ## Required changes
*  Changes in Boots, Osie and any other Cacher data model dependent projects (Hegel)
*  Remove the targets CLI completely.
*  Changes in tink_server to create the workflow with the hardware-id instead of target-id.
*  Changes in the db to remove the targets table
*  Removing targets proto files and go files.
*  Remove Cacher dependency (separate issue)
*  Update Boots to use `workflow` as default mode and accordingly update Osie  

Note: The above changes will be done by keeping in mind that the new data model will be used always when it comes to execute a workflow through tinkerbell.  

### Questions  
* Do we need to maintain backward compatibility?
* Do we plan to use a new data model in Packet infra ? If so, how do we plan to migrate existing cacher models to new tinkerbell models ? We would require migration utility.

