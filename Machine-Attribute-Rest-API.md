## Machine Attribute Rest API
This Api help to create,update and get the mmachinmade, machinetype, machinemodel, machineSpare for the company.
These value are used while creating the Asset for the company.
 
### GET: /api/machine/{type}?companyId=xxx
Get the details about the machinmade, machinetype, machinemodel, machineSpare.

    type : machinemake |machinetype |machinemodel|machineSpare

Example : api/machine/machineSpare?companyId=1
#### Header
    Content-Type : For sending the json data pass application/json   
    token : Get token value on successful login, pass that.
    Accept : For getting the json data pass application/json 

#### Response:
	{
	  "statusCode": 1,
	  "msg": "SUCCESS",
	  "data": [
		{
		  "companyId": 1,
		  "machineId": 1,
		  "machineName": "HDD",
		  "type": null,
		  "description": "Hard disk",
		  "rate": 100
		},
		{
		  "companyId": 1,
		  "machineId": 2,
		  "machineName": "CD",
		  "type": null,
		  "description": "CD drive",
		  "rate": 100
		},
		{
		  "companyId": 1,
		  "machineId": 3,
		  "machineName": "SDD",
		  "type": null,
		  "description": "SD hard disk",
		  "rate": 200
		}
	  ]
	}
### Create machine attributes
#### API: POST /api/machine/{type}
Create the the details about the machinmade, machinetype, machinemodel, machineSpare for company.

    type : machinemake |machinetype |machinemodel|machineSpare

Example : POST api/machine/machineMake
#### Header
    Content-Type : For sending the json data pass application/json   
    token : Get token value on successful login, pass that.
    Accept : For getting the json data pass application/json 
#### Request:
    {
      "companyId": 1,
      "machineName": "DELL",
      "type": "MACHINEMAKE",
      "description": "Dell company product",
      "rate": null      
    }
#### Response:
    {
      "statusCode": 1,
      "msg": "Successfully created"
     }	

### Update machine attributes
#### API: PUT /api/machine
Updates the the details about the machinmade, machinetype, machinemodel, machineSpare for company. companyId and machineId are mandatory fields.

#### Header
    Content-Type : For sending the json data pass application/json   
    token : Get token value on successful login, pass that.
    Accept : For getting the json data pass application/json 
#### Request:
	{
		  "companyId": 1,
		  "machineId":15,
		  "machineName": "DELL",
		  "type": "MACHINEMAKE",
		  "description": "Dell laptop"
		  
	}
#### Response:
    {
      "statusCode": 1,
      "msg": "Successfully updated"
     }	
