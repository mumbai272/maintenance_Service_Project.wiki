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
This API is to get the logged ticket for asset. You can filter the result by passing the statu and clientId as query parm 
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
		  "assetId": 1,
		  "logCreatedDate": "01/06/2016 05:30:00",
		  "maintainanceType": "Planned",
		  "assetProblem": "battery is not working",
		  "criticality": "MEDIUM",
		  "logThrough": "APP",
		  "comments": "battery is not charing and it looks like it is dead",
		  "status": "INPROGRESS"
		}
	  ]
	}