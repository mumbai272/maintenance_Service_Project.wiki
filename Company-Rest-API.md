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
Create new client company data into system for passed company Id(admin companyId). 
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