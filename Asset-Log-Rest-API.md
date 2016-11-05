### Asset Log Rest API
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