### User Rest API
* [User Registration API](https://github.com/mumbai272/maintenance_Service_Project/wiki/User-Rest-API#user-registration-api)
* [Add User API](https://github.com/mumbai272/maintenance_Service_Project/wiki/User-Rest-API#add-user-api)
* [Get Users](https://github.com/mumbai272/maintenance_Service_Project/wiki/User-Rest-API#get-users)
* [Approve User](https://github.com/mumbai272/maintenance_Service_Project/wiki/User-Rest-API#approve-user)
* [Reject User](https://github.com/mumbai272/maintenance_Service_Project/wiki/User-Rest-API#reject-user)
* [Forgot Password](https://github.com/mumbai272/maintenance_Service_Project/wiki/User-Rest-API#forgot-password)
* [Update User profile](https://github.com/mumbai272/maintenance_Service_Project/wiki/User-Rest-API#update-user-profile)
* [Delete User](https://github.com/mumbai272/maintenance_Service_Project/wiki/User-Rest-API#delete-user)

### User Registration API
This API is for user registration. Users are not activated until admin approves the registration. 
#### Request: Post /api/user/register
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
#### Request:Post /api/user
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
### Get Users
This API is get users list for company. Status is optional field, by default it is gets active user.
Possible value for the status are a,r,d and n.
#### Request: GET /api/user?status=r&companyId=1&fetchAddress=true&role=3

#### Header
    Content-Type : For sending the json data pass application/json   
    token : Get token value on successful login, pass that.
    Accept : For getting the json data pass application/json 

#### Request parameter.
    status: It optional field. If not passed by default it will fetch active(a) user. Possible values a,r,d and n.
    companyId: To get the user belongs to passed company
    fetchAddress: It is boolean value true/ false. if true it will return address details along with user details.
    role: returns the user with passed role. only admin can filter by the role.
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
### Approve User
This API is allows the admin user to approve the user registration request.
#### Request: UPDATE /api/user/approve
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

### Reject User
This API is allows the admin user to REJECT the user registration request.
#### Request: POST /api/user/reject
	{  
	  "userId":2,
	  "rejectionReason":"invlid email id"
	}
#### Header
    Content-Type : For sending the json data pass application/json   
    token : Get token value on successful login, pass that.
    Accept : For getting the json data pass application/json 
#### Response:
	{
	  "statusCode": 1,
	  "msg": "User rejected is successful"
	}

### Forgot password
This Api returns the user credentials for user through email.
 
#### Request: POST /api/user/forgotPassword
	{
		"emailId":"vinayak.s.mumbai+4@gmail.com",
		"phoneno":"9742025792"
	}
#### Header
    Content-Type : For sending the json data pass application/json   
    Accept : For getting the json data pass application/json 

#### Response:
	{
	  "statusCode": 1,
	  "msg": "New password is sent to yout emailId successful"
	}
### Update user profile
This Api updates the user profile, it includes updating user details, address details and employment details. only mandatory field is userId. API will update the data if passed. Only admin can update companyid of user.
#### Request: PUT /api/user
	{
		"user": {
			"userId": 8,
			"userName": "amit123",
			"firstName": "Amit",
			"middleName": "s",
			"lastName": "Mumbai",
			"phoneno": "",
			"roleId": 3,
			"gender": "M",
			"emailId": null,
			"companyId": null
		},
		"address": {
			"addressDesc": "Residential Address",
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
			"website": null,
			"mailId": null
		},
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
	  "msg": "User profile update is successful"
	}
### Delete User
This Api delete user. only admin can delete all the user.Client admin can delete user
 
#### Request: Delete /api/user/{userId}
	pass the userId as path param to delete the user.
#### Header
    Content-Type : For sending the json data pass application/json   
    Accept : For getting the json data pass application/json 

#### Response:
	{
	  "statusCode": 1,
	  "msg": "User delete successful"
	}