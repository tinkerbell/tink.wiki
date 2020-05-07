## Overview

We are moving away from the current Cacher data model in favor of a new data model supported by Tink. The purpose for this change is to simplify the data model so that it is more intuitive for both humans and Tink.  
The data should be structured in a way such that the information is split into two groups: information directly required by Tink to operate and anything else that will be relevant to other parts of the system, considered metadata. There should not be any superfluous, unused data.

Below is a comparison between the old (Cacher) and the proposed (Tink) data models.


## Old data model (Cacher)

```
{
   "id":"fde7c87c-d154-447e-9fce-7eb7bdec90c0",
   "arch":"x86_64",
   "name":"node2",
   "type":"node",
   "state":"provisioning",
   "vlan_id":3210,
   "efi_boot":false,
   "instance":{

   },
   "services":{

   },
   "allow_pxe":true,
   "plan_slug":"c2.medium.x86",
   "allow_workflow":true,
   "management":{
      "type":"ipmi",
      "address":"192.168.1.5",
      "gateway":"192.168.1.1",
      "netmask":"255.255.255.240"
   },
   "bonding_mode":5,
   "ip_addresses":[
      {
         "cidr":31,
         "type":"data",
         "public":false,
         "address":"172.16.1.35",
         "enabled":true,
         "gateway":"172.16.1.34",
         "netmask":"255.255.255.254",
         "network":"172.16.1.34",
         "management":true,
         "address_family":4
      }
   ],
   "manufacturer":{
      "id":"f7dbf901-d210-4594-ab82-f529a36bdd70",
      "slug":"supermicro"
   },
   "facility_code":"nrt1",
   "network_ports":[
      {
         "id":"356d1cf0-498f-46c6-b2e6-d5fdfdd5c5b3",
         "data":{
            "mac":"00:00:00:00:00:00",
            "bond":null
         },
         "name":"ipmi0",
         "type":"ipmi"
      }
   ],
   "plan_version_slug":"baremetal_0_01",
   "preinstalled_operating_system_version":{

   }
}
```

## Proposed data model (Tink)
```
{
   "id": "fde7c87c-d154-447e-9fce-7eb7bdec90c0",
   "tags": [ .. ],                     // tags for the hardware, optional
   "network": {
     "interfaces": [{
       "dhcp": {
         "mac": "00:00:00:00:00:00",     // MAC address for lookup
         "ip": {
           "address": "172.16.1.35",     // IP address to hand out
           "family": 4,                  // address family (4 or 6), defaults to 4
           "cidr": 31,                   // the CIDR, must match netmask (if provided)
           "netmask": "255.255.255.254", // the netmask, much match cidr (if provided)
           "gateway": "192.168.1.1"      // gateway address (optional? no default)
         },
         "hostname": "server001",        // hostname (optional, no default) 
         "lease_time": 86400,            // expiration in secs (optional, default: 86400)  
         "name_servers": [ .. ],         // DNS servers (optional, no default)
         "time_servers": [ .. ],         // NTP servers (optional, no default)  
         "arch": <string> 	           // Architecture of machine, saved after DHCP
         "uefi": <bool>                  // Whether this is UEFI, saved after DHCP
       }, 
       "netboot": {
         "ipxe": {  
           "url": "http://<url>/menu.ipxe",
           "contents": "#!ipxe\nboot"
         },
         "osie" : {
           "base_url": "http://ip/path",  // default is empty, and tink uses the path that the default setup.sh script produces
           "kernel": "vmlinuz-x86_64",    // default is empty, and tink uses the default vmlinuz name + arch
           "initrd": "initramfs-x86_64"   // default is empty, and tink uses the default initramsfs name + arch
         }
       }
     }],
     "default" : {
       // if there are multiple interfaces utilizing the same information
       // under the network blocks, defaults can be specified here
       "dhcp": {
         "name_servers": [ .. ]
       },
       "netboot": {
         "osie" : {
           "base_url": "http://ip/path"
         }
       }
     }
   },
   "metadata": {  
     "state" : <string> // state of the hardware 
     "bonding_mode" : <int> 
     "manufacturer" : {  
        "id": <string>,  
        "slug": <string> 
     }
     "instance": { ... },      
     "custom": { 
        "preinstalled_operating_system_version: {...},  
       "private_subnets": [<string>] 
     },  
     "facility": {  
        "plan_slug": <string>,
        "plan_version_slug": <string>,
        "facility_code":<string>  
     } 
   } 
}
```
### Required changes (TBD)

### Questions
1. Are `allow_pxe` and `allow_workflow` needed?
   - GG: It should work by setting workflow as the default mode. However, I'm not sure if there could be a use case where we do not want the worker to PXE or boot into workflow mode.

2. Should the DHCP settings just be kept in one place (i.e., a list under `network`) instead of having a top-level `dhcp` as well as one under `network`?
   - GG: That would absolutely simplify things.
3. network should be a map of map, and default show go into network as network.defaults. The current array should be under network.interfaces.