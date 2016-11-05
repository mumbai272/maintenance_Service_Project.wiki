#**Rest API Documentation**
## Login Rest API

### Post: /api/login
#### Request:

    {
	 "username":"vinayak123",
	 "password":"password123"
    }

#### Response:
	{
	  "statusCode": 1,
	  "msg": "SUCCESS",
	  "user": {
		"userId": 1,
		"userName": "vinayak123",
		"clientName": null,
		"firstName": "vinayak",
		"middleName": null,
		"lastName": "mumbai",
		"phoneno": "97420256792",
		"role": "admin",
		"gender": "M",
		"emailId": "vinayak.s.mumbai@gmail.com",
		"address": null
	  },
	  "company": {
		"companyId": 1,
		"clientId": 1,
		"clientName": "UPN",
		"description": "Upnal CNC",
		"address": null
	  },
	  "token": "1_1476911644974_fNBVFRCNwjqs"
	}

    

### GET: /api/logout/{userId}
#### Request:/api/logout/1
#### Header
    Content-Type : For sending the json data pass application/json   
    token : Get token value on successful login, pass that.
    Accept : For getting the json data pass application/json   

##### Response

    {
      "statusCode": 1,
      "msg":  "Logout SuccessFull"
    }


## Company Rest API
### GET: /api/client/{ComapanyId}?clientId=xxx&fetchAddress=true
Return the company data for passed company id and client id.
* fetchAddress: return the address of company if it is true. Default value is false.
 
#### Request: api/client/1?clientId=2
#### Header
    Content-Type : For sending the json data pass application/json   
    token : Get token value on successful login, pass that.
    Accept : For getting the json data pass application/json 

#### Response:
	{
	  "statusCode": 1,
	  "msg": "SUCCESS",
	  "companys": [
		{
		  "companyId": 1,
		  "clientId": 5,
		  "clientName": "Amazon",
		  "description": "amazon test",
		  "address": {
			"addressId": 17,
			"addressDesc": "Amazon OFFICE",
			"street1": "no 29 SVS",
			"street2": "KSL-II stage",
			"street3": "vijaynagar",
			"country": "India",
			"state": "Karnataka",
			"city": "Bangalore",
			"location": "vijaynagar",
			"zipCode": "560021",
			"phoneNo": null,
			"mobileNo": "9448123456",
			"faxNo": "080-3111111111",
			"website": "test3.org",
			"mailId": "test5@test.com"
		  }
		},
		{
		  "companyId": 1,
		  "clientId": 2,
		  "clientName": "TRO",
		  "description": "Trolion",
		  "address": {
			"addressId": 14,
			"addressDesc": "Trolion OFFICE",
			"street1": "no 29 SVS",
			"street2": "KSL-II stage",
			"street3": "Hebbal",
			"country": "India",
			"state": "Karnataka",
			"city": "Bangalore",
			"location": "Hebbal",
			"zipCode": "560021",
			"phoneNo": null,
			"mobileNo": "9448123956",
			"faxNo": "080-3111111111",
			"website": "test.rg",
			"mailId": "test1@test.com"
		  }
		}
	  ]
	}



### POST: /api/client
Create new client data into system for passed company Id. 
#### Header
    Content-Type : For sending the json data pass application/json   
    token : Get token value on successful login, pass that.
    Accept : For getting the json data pass application/json 
#### Request:
	{
		"companyId": 1,
		"clientName": "Amazon",
		"description": "amazon test",
		"address": {
			"addressDesc": "Amazon OFFICE",
			"street1": "no 29 SVS",
			"street2": "KSL-II stage",
			"street3": "vijaynagar",
			"country": "India",
			"state": "Karnataka",
			"city": "Bangalore",
			"location": "vijaynagar",
			"zipCode": "560021",
			"phoneNo": null,
			"mobileNo": "9448123456",
			"faxNo": "080-3111111111",
			"website": "",
			"mailId": "test@test.com"
		}
	}

#### Response:

	{
		"statusCode": 1
		"msg": "Successfully created"
		
	}

## Machine Rest API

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

## Asset Rest API

### Post: /api/asset
#### Header
    Content-Type : For sending the json data pass application/json   
    token : Get token value on successful login, pass that.
    Accept : For getting the json data pass application/json 
#### Request:	
	{ 
		"companyId":1,
		"clientId":2,
		"machineType":1,
		"machineMake":2,
		"machineModel":1,
		"assetNo":"1",
		"assetDescription":"Driller",
		"manifactureSLNo":"sl-02",
		"instSLNo":"INSTNo-01",
		"dataOfMfg":"1990-02-01",
		"installDate":"1990-06-01",
		"assetUsage":20,    
		"assetImage":"",    
		"location":"Bangalore",    
		"purchaseCost":10000,    
		"isWarranty":"T",    
		"warrantyStartDate":"1990-06-01",
		"warrantyEndDate":"1994-02-01",
		"isActive":"T",    
		"status":"Active"
	}
#### Response
	{
	  "statusCode": 1,
	  "msg": "Successfully created",
	}


### Update Asset
	
#### Header
    Content-Type : For sending the json data pass application/json   
    token : Get token value on successful login, pass that.
    Accept : For getting the json data pass application/json
#### Request: PUT: /api/asset
	{ 
			"assetId":8,
			"companyId":1,
			"clientId":2,
			"machineTypeId":1,
			"machineMakeId":2,
			"machineModelId":1,
			"assetNo":"1",
			"assetDescription":"Wooden Driller",
			"manifactureSLNo":null,
			"instSLNo":"INSTNo-01",
			"dataOfMfg":"",
			"installDate":"1990-06-01",
			"assetUsage":20,    
			"assetImage":"",    
			"location":"Mysore",    
			"purchaseCost":10,    
			"isWarranty":"T",    
			"warrantyStartDate":"1990-06-01",
			"warrantyEndDate":"1994-02-01",
			"isActive":"T",    
			"status":"A"
		}
#### Response
	{
	  "statusCode": 1,
	  "msg": "Successfully Updated"
	}

### Get Asset API
Get the Asset for logged in user base on the role. If Logged in user role is admin it gets all the assets of its client. If logged in user is client it will gets the asset of his company.
#### URL: GET api/asset?status=xxx
#### Request Parameter
    status: pass the required status like, A,D by default this api get the Active Assets
#### Header
    Content-Type : For sending the json data pass application/json   
    token : Get token value on successful login, pass that.
    Accept : For getting the json data pass application/json 
	
#### Response
	{
	  "statusCode": 1,
	  "msg": "SUCCESS",
	  "assets": [
		  {
			"companyId": 1,
			"clientId": 3,
			"machineType": {
			  "companyId": 1,
			  "machineId": 1,
			  "machineName": "SERVER",
			  "type": null,
			  "description": "Server machines",
			  "rate": null
			},
			"machineMake": {
			  "companyId": 1,
			  "machineId": 2,
			  "machineName": "DELL",
			  "type": null,
			  "description": "",
			  "rate": null
			},
			"machineModel": {
			  "companyId": 1,
			  "machineId": 1,
			  "machineName": "HPSLIM",
			  "type": null,
			  "description": "HP SLIM MODEL",
			  "rate": null
			},
			"assetNo": "1",
			"assetDescription": "wood cutter",
			"manifactureSLNo": "sl-02",
			"instSLNo": "INSTNo-01",
			"dataOfMfg": "1990-02-01",
			"installDate": "1990-06-01",
			"uomId": null,
			"timeUnit": null,
			"assetUsage": 20,
			"assetImage": "",
			"location": "Bangalore",
			"purchaseCost": 10000,
			"isWarranty": "T",
			"warrantyStartDate": "1990-06-01",
			"warrantyEndDate": "1994-02-01",
			"rating": null,
			"isActive": null,
			"status": "A",
			"entryBy": null,
			"entryDate": null,
			"modifiedBy": null,
			"modifiedDate": null,
			"authenticatedBy": null,
			"authenticateDate": null
		  }
		]
	  }

## Maintenance Type Rest API

### GET: /api/maintenaceType/{companyId}
Returns the maintenance type for the company.
#### Header
    Content-Type : For sending the json data pass application/json   
    token : Get token value on successful login, pass that.
    Accept : For getting the json data pass application/json 

#### Response:
	{
	  "statusCode": 1,
	  "msg": "SUCCESS",
	  "maintenanceTypes": [
		  {
			"typeId": 1,
			"typeCode": "Planned",
			"typeDesc": "Planned Maintenance",
			"planned_maint": "T",
			"breakdown": "F"
		  },
		  {
			"typeId": 2,
			"typeCode": "BreakDown",
			"typeDesc": "BreakDown Maintenance",
			"planned_maint": "F",
			"breakdown": "T"
		  }
		]
	  }
## Company Attribute Rest API

### GET: api/company/attributes/{attributeType}/{companyId}
Returns the Company attribute like Designation, department of company.
Here attributeType value are designation, department
#### Header
    Content-Type : For sending the json data pass application/json   
    token : Get token value on successful login, pass that.
    Accept : For getting the json data pass application/json 
#### Request : GET /api/company/attributes/department/1
#### Response:
	{
		"statusCode": 1,
		"msg": "SUCCESS",
		"attributes": [
			{
				"attributeType": "DEPARTMENT",
				"attributeValue": "Human Resource",
				"id": 1
			},
			{
				"attributeType": "DEPARTMENT",
				"attributeValue": "Research and Developement",
				"id": 2
			},
			{
				"attributeType": "DEPARTMENT",
				"attributeValue": "Design",
				"id": 3
			}
		]
	}