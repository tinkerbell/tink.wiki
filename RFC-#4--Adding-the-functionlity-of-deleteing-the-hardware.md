## Introducing `delete` command for the hardware in tink cli

	Following are the thoughts for the above task:

1. There will be **`soft delete`** for hardware since the same hardware can be used in future as well.
2. Delete command will be based on `hardware-id` as follows:  
        `tink hardware delete <hardware-id>`  

3. There are multiple ways through which user can know the `hardware-id` of a particular hardware. 

   1. #### If user knows the MAC address or IP address of the `hardware` which needs to be deleted:
       In above case user should run any of the following command   
                     * `tink hardware mac <MAC address>`  
                     * `tink hardware ip <IP address>`
            
	##### Existing behaviour:  
      The above commands will return the `hardware data` of that particular hardware in json format which consist of `hardware-id` as a value of the field/key`"id"`.

      ##### Changes needs to be done:  
    * The above commands will return only few relevent fields like `hardware-id`, `MAC address`, `IP address`, `hostname` etc for that particular `MAC address/IP address`.
    * There should be a flag in these command which, when provided, should result in it's existing behaviour which is returning complete hardware data.  

	After getting the `hardware-id` user can provide that to following command to delete the `hardware`:   

       `tink hardware delete <hardware-id>`
	
   2. #### List all the hardwares present in the database:
       Following api list all the hardwares:  
       `tink hardware all`
       ##### Existing behaviour:  
      Currently this cli/api provides the list of `hardware data`(in json) of all the hardwares present in the database.   
       The output of this API will be more clumpsy when more and more hardwares will be pushed/added in the database.   

       ##### Changes needs to be done:  
      We are planning to modify this CLI/API to list only the following three details for each hardware in a tabular format:  
        * `hardware-id`
        * `primary MAC address`
        * `IP address`  
This list will give user a bit more easy way to know which `MAC address` or `IP address` belongs to which `hardware-id`.   
Then user will get to know `hardware-id` of hardware which he wants to delete on the basis of relation of the above three items.   
Then that `hardware-id` will be provided to following command  to delete the hardware:  
            `tink hardware delete <hardware-id>`

## Few more changes in the `tink hardware` cli:

 1. Validation of `hardware-id` and `MAC address` while pushing the hardwares.
 2. Change the name of cli `tink hardware push` to `tink hardware create`.
 3. Change the name of cli `tink hardware all` to `tink hardware list`.