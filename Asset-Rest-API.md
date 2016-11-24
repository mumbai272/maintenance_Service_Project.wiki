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
			"machineType":7,
			"machineMake":15,
			"machineModel":14,
			"assetNo":"1",
			"assetDescription":"Laptop",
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
		  "assetId": 3,
		  "companyId": 1,
		  "clientId": 3,
		  "clientCode": "MT",
		  "machineType": {
			"companyId": 1,
			"machineId": null,
			"machineName": "laptop",
			"type": "MACHINETYPE",
			"description": "laptop machine",
			"rate": null
		  },
		  "machineMake": {
			"companyId": 1,
			"machineId": null,
			"machineName": "DELL",
			"type": "MACHINEMAKE",
			"description": "Dell laptop",
			"rate": null
		  },
		  "machineModel": {
			"companyId": 1,
			"machineId": null,
			"machineName": "MACAIR",
			"type": "MACHINEMODEL",
			"description": "MAC AIR",
			"rate": null
		  },
		  "assetNo": "1",
		  "assetDescription": "Dell inspiron 1546",
		  "manifactureSLNo": "sl-04",
		  "instSLNo": "INSTNo-04",
		  "dataOfMfg": null,
		  "installDate": null,
		  "uomId": null,
		  "timeUnit": null,
		  "assetUsage": 20,
		  "assetImage": "",
		  "location": "Bangalore",
		  "purchaseCost": 10000,
		  "isWarranty": "T",
		  "warrantyStartDate": null,
		  "warrantyEndDate": null,
		  "rating": null,
		  "isActive": "T",
		  "status": "A",
		  "entryBy": "anand123",
		  "entryDate": null,
		  "modifiedBy": null,
		  "modifiedDate": null,
		  "authenticatedBy": "anand123",
		  "authenticateDate": null
		},
		{
		  "assetId": 4,
		  "companyId": 1,
		  "clientId": 3,
		  "clientCode": "MT",
		  "machineType": {
			"companyId": 1,
			"machineId": null,
			"machineName": "laptop",
			"type": "MACHINETYPE",
			"description": "laptop machine",
			"rate": null
		  },
		  "machineMake": {
			"companyId": 1,
			"machineId": null,
			"machineName": "DELL",
			"type": "MACHINEMAKE",
			"description": "Dell laptop",
			"rate": null
		  },
		  "machineModel": {
			"companyId": 1,
			"machineId": null,
			"machineName": "MACAIR",
			"type": "MACHINEMODEL",
			"description": "MAC AIR",
			"rate": null
		  },
		  "assetNo": "1",
		  "assetDescription": "Dell inspiron 1505",
		  "manifactureSLNo": "sl-05",
		  "instSLNo": "INSTNo-05",
		  "dataOfMfg": null,
		  "installDate": null,
		  "uomId": null,
		  "timeUnit": null,
		  "assetUsage": 20,
		  "assetImage": "",
		  "location": "Bangalore",
		  "purchaseCost": 10000,
		  "isWarranty": "T",
		  "warrantyStartDate": null,
		  "warrantyEndDate": null,
		  "rating": null,
		  "isActive": "T",
		  "status": "A",
		  "entryBy": "anand123",
		  "entryDate": null,
		  "modifiedBy": null,
		  "modifiedDate": null,
		  "authenticatedBy": "anand123",
		  "authenticateDate": null
		},
		{
		  "assetId": 5,
		  "companyId": 1,
		  "clientId": 2,
		  "clientCode": "TRO",
		  "machineType": {
			"companyId": 1,
			"machineId": null,
			"machineName": "laptop",
			"type": "MACHINETYPE",
			"description": "laptop machine",
			"rate": null
		  },
		  "machineMake": {
			"companyId": 1,
			"machineId": null,
			"machineName": "DELL",
			"type": "MACHINEMAKE",
			"description": "Dell laptop",
			"rate": null
		  },
		  "machineModel": {
			"companyId": 1,
			"machineId": null,
			"machineName": "MACAIR",
			"type": "MACHINEMODEL",
			"description": "MAC AIR",
			"rate": null
		  },
		  "assetNo": "1",
		  "assetDescription": "Mobile",
		  "manifactureSLNo": "sl-02",
		  "instSLNo": null,
		  "dataOfMfg": null,
		  "installDate": null,
		  "uomId": null,
		  "timeUnit": null,
		  "assetUsage": null,
		  "assetImage": null,
		  "location": null,
		  "purchaseCost": null,
		  "isWarranty": null,
		  "warrantyStartDate": null,
		  "warrantyEndDate": null,
		  "rating": null,
		  "isActive": null,
		  "status": "A",
		  "entryBy": "vinayak123",
		  "entryDate": null,
		  "modifiedBy": null,
		  "modifiedDate": null,
		  "authenticatedBy": "vinayak123",
		  "authenticateDate": null
		}
	  ]
	}
### Delete Asset API
Delete the Assets.
#### URL: DELETE api/asset/{assetId}
#### Parameter
    assetId: pass the required assetId that needs to be deleted.
#### Header
    Content-Type : For sending the json data pass application/json   
    token : Get token value on successful login, pass that.
    Accept : For getting the json data pass application/json 
	
#### Response
    {
      "statusCode": 1,
      "msg": "Successfully deleted"
     }