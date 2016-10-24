## User Rest API

### Post: /api/user/register
This API is for user registration. Users are not activated until admin approves the registration. 
#### Request:
	{
		"userName":"admin123",
		"password":"password123",
		"name":"admin",
		"phoneno":"9742025793",
		"emailId":"anand123@gmail.com",
		"client":"Trolian"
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

### Add user API
This API is to add user. New user will get the email from system with credential details. Users are not activated until user logs in and update there profile. 
#### Request:Post: /api/user
	{
		"name": "vinayak4",
		"phoneno": "9742025792",
		"emailId": "vinayak.s.mumbai+4@gmail.com",
		"companyId": 1,
		"roleTypeId": 3,
		"employment": {
			"designation": 6,
			"department": 2,
			"hourRate": 1000,
			"joiningDay": "2016-06-01"
		}
	}
#### Header
    Content-Type : For sending the json data pass application/json   
    token : Get token value on successful login, pass that.
    Accept : For getting the json data pass application/json  

#### Response:
	{
	  "statusCode": 1,
	  "msg": "User creation is successful"
	}
### GET: /api/user?status=r&companyId=xxx&fetchAddress=true
This API is get users list for company. Status is optional field, by default it is gets active user.
Possible value for the status are a,r,d and n.
#### Request: /api/user?status=r&companyId=1&fetchAddress=true

#### Header
    Content-Type : For sending the json data pass application/json   
    token : Get token value on successful login, pass that.
    Accept : For getting the json data pass application/json 

#### Request parameter.
    status: It optional field. If not passed by default it will fetch active(a) user. Possible values a,r,d and n.
    companyId: To get the user belongs to passed company
    fetchAddress: It is boolean value true/ false. if true it will return address details along with user details.
#### Response
	{
		"statusCode": 1,
		"msg": "SUCCESS",
		"users": [
				{
					"userId": 2,
					"userName": "97fE",
					"firstName": "Amit",
					"middleName": null,
					"lastName": null,
					"phoneno": "9742025793",
					"role": null,
					"gender": null,
					"emailId": "amit123@gmail.com"
				},
				{
					"userId": 4,
					"userName": "PfxBw",
					"firstName": "Anand",
					"middleName": null,
					"lastName": null,
					"phoneno": "9742025793",
					"role": null,
					"gender": null,
					"emailId": "anand123@gmail.com"
				}
			]
		}
### UPDATE: /api/user/approve
This API is allows the admin user to approve the user registration request.
#### Request: 
	{
		"userId":1,
		"roleTypeId":1,
		"clientId":2
	}
#### Header
    Content-Type : For sending the json data pass application/json   
    token : Get token value on successful login, pass that.
    Accept : For getting the json data pass application/json 
#### Response:
	{
	  "statusCode": 1,
	  "msg": "User approval is successful",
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

