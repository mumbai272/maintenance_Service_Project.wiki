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