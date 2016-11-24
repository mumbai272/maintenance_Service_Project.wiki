### Create Asset Log
This API is for log ticket for asset. 
#### Request: Post /api/asset/logs
	{
		"companyId":1,
		"clientId":2,
		"assetId":1,
		"logCreatedDate":"2016-06-01",
		"maintainanceType":1,
		"assetProblem":"battery is not working",
		"criticality":"MEDIUM",
		"logThrough":"APP",
		"comments":"battery is not charing and it looks like it is dead"
	}

#### Header
    Content-Type : For sending the json data pass application/json   
    token : Get token value on successful login, pass that.
    Accept : For getting the json data pass application/json  

#### Response:
	{
	  "statusCode": 1,
	  "msg": "User registration is successful",
	}
### Get Asset Log Rest API
This API is to get the logged ticket for asset. You can filter the result by passing the status and clientId as query parm 
#### Request: GET /api/asset/logs?clientId=2&status=new 
	status: it is optional and possible value are NEW,COMPLETE,CANCEL,INPROGRESS 
	clientId: it is optional field just filter by the client Id.
	
#### Header
    Content-Type : For sending the json data pass application/json   
    token : Get token value on successful login, pass that.
    Accept : For getting the json data pass application/json  

#### Response:
	{
	  "statusCode": 1,
	  "msg": "SUCCESS",
	  "assetLogs": [
		{
		  "logId": 1,
		  "companyId": 1,
		  "clientId": 2,
		  "clientCode": "TRO",
		  "assetId": 1,
		  "machineName": "Laptop",
		  "logCreatedDate": "01/06/2016",
		  "maintainanceType": "Planned",
		  "assetProblem": "battery is not working",
		  "criticality": "MEDIUM",
		  "logThrough": "APP",
		  "comments": "battery is not charing and it looks like it is dead",
		  "status": "INPROGRESS"
		},
		{
		  "logId": 2,
		  "companyId": 1,
		  "clientId": 2,
		  "clientCode": "TRO",
		  "assetId": 1,
		  "machineName": "Laptop",
		  "logCreatedDate": "01/06/2016",
		  "maintainanceType": "Planned",
		  "assetProblem": "Machin not working ",
		  "criticality": "MEDIUM",
		  "logThrough": "APP",
		  "comments": "Machine Broken down and is not working from last 10 days. Your engineet look into but still no solution is provided",
		  "status": "INPROGRESS"
		},
		{
		  "logId": 3,
		  "companyId": 1,
		  "clientId": 2,
		  "clientCode": "TRO",
		  "assetId": 1,
		  "machineName": "Laptop",
		  "logCreatedDate": "01/06/2016",
		  "maintainanceType": "Planned",
		  "assetProblem": "Machin not working ",
		  "criticality": "MEDIUM",
		  "logThrough": "APP",
		  "comments": "Machine Broken down and is not working from last 10 days. Your engineet look into but still no solution is provided",
		  "status": "NEW"
		}
	  ]
	}
### Assign Asset Log
This API is for Assign logged ticket to service engineer. 
#### Request: Post api/asset/logs/assign
	{
		"logId":1,
		"assignedTo":1,
		"expServiceDateTime":"24/11/2016 12:30:00",
		"workType":"breakdown",
		"plannedHours":8
	}
#### Header
    Content-Type : For sending the json data pass application/json   
    token : Get token value on successful login, pass that.
    Accept : For getting the json data pass application/json  

#### Response:
	{
	  "statusCode": 1,
	  "msg": "SUCCESS",
	}
### Get Assigned task for Asset Log
This API is to get the assigned ticket for asset log for passed logID. 
#### Request: GET /api/asset/logs/assign/{logId} 
	
#### Header
    Content-Type : For sending the json data pass application/json   
    token : Get token value on successful login, pass that.
    Accept : For getting the json data pass application/json  

#### Response:
	{
	  "statusCode": 1,
	  "msg": "SUCCESS",
	  "assetLogs": [
		{
		  "log": null,
		  "assignId": 1,
		  "assignedTo": {
			"userId": 3,
			"userName": "vinayak.s.mumbai+4@gmail.com",
			"name": "vinayak4"
		  },
		  "expServiceDateTime": "07/11/2016 05:30:00",
		  "workType": "breakdown",
		  "plannedHours": 8,
		  "status": "COMPLETE",
		  "startDateTime": "07/11/2016 11:36:42",
		  "startAddress": "hsr layout",
		  "endDateTime": "07/11/2016 11:37:04",
		  "endAddress": "hsr lauout"
		},
		{
		  "log": null,
		  "assignId": 6,
		  "assignedTo": {
			"userId": 3,
			"userName": "vinayak.s.mumbai+4@gmail.com",
			"name": "vinayak4"
		  },
		  "expServiceDateTime": "24/11/2016 12:30:00",
		  "workType": "Sale",
		  "plannedHours": 2,
		  "status": "NEW",
		  "startDateTime": null,
		  "startAddress": null,
		  "endDateTime": null,
		  "endAddress": null
		}
	  ]
	}
### Get Assigned Asset Log Rest API- don't use this
This API is to get the assigned logged ticket for asset to logged in service engineer.
#### Request: GET /api/asset/logs/assign 
	
#### Header
    Content-Type : For sending the json data pass application/json   
    token : Get token value on successful login, pass that.
    Accept : For getting the json data pass application/json  

#### Response:
	{
	  "statusCode": 1,
	  "msg": "SUCCESS",
	  "assetLogs": [
		{
		  "log": {
			"logId": 1,
			"companyId": 1,
			"clientId": 2,
			"assetId": 1,
			"logCreatedDate": null,
			"maintainanceType": null,
			"assetProblem": "battery is not working",
			"criticality": "MEDIUM",
			"logThrough": "APP",
			"comments": "battery is not charing and it looks like it is dead",
			"status": "INPROGRESS"
		  },
		  "assignId": 1,
		  "assignedTo": {
			"userId": 3,
			"userName": "vinayak.s.mumbai+4@gmail.com",
			"name": "vinayak4"
		  },
		  "expServiceDateTime": "07/11/2016 05:30:00",
		  "workType": "breakdown",
		  "plannedHours": 8,
		  "status": "NEW"
		},
		{
		  "log": {
			"logId": 1,
			"companyId": 1,
			"clientId": 2,
			"assetId": 1,
			"logCreatedDate": null,
			"maintainanceType": null,
			"assetProblem": "battery is not working",
			"criticality": "MEDIUM",
			"logThrough": "APP",
			"comments": "battery is not charing and it looks like it is dead",
			"status": "INPROGRESS"
		  },
		  "assignId": 6,
		  "assignedTo": {
			"userId": 3,
			"userName": "vinayak.s.mumbai+4@gmail.com",
			"name": "vinayak4"
		  },
		  "expServiceDateTime": "24/11/2016 12:30:00",
		  "workType": "Sale",
		  "plannedHours": 2,
		  "status": "NEW"
		}
	  ]
	}

### Start or end Assigned Asset Log Rest API
This API is to Start and end the assigned ticket for asset for logged in service engineer.
#### Request: PUT /api/asset/logs/assign/{assignId}/{action}/{location}
Example: /api/asset/logs/assign/1/end/hsrLayout

	assignId: assigedid of ticket.
        action: start|end only these value need to be passed
        location: get location from GPS.
#### Header
    Content-Type : For sending the json data pass application/json   
    token : Get token value on successful login, pass that.
    Accept : For getting the json data pass application/json  

#### Response:
	{
	  "statusCode": 1,
	  "msg": "Job Successfully ended"
	}
