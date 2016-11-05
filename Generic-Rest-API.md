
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