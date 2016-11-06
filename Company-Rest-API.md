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
		  "clientId": 4,
		  "clientName": "INTC",
		  "description": "Intel",
		  "tinNo": null,
		  "cstNo": null,
		  "serviceTaxNO": null,
		  "eccNo": null,
		  "cinNo": null,
		  "panNo": null,
		  "address": {
			"addressId": 9,
			"addressDesc": "nous OFFICE",
			"street1": "no 29 SVS",
			"street2": "KSL-II stage",
			"street3": "HSR layout",
			"country": "India",
			"state": "Karnataka",
			"city": "Bangalore",
			"location": "HSR Layout",
			"zipCode": "560021",
			"phoneNo": null,
			"mobileNo": "9448123456",
			"faxNo": "080-3111111111",
			"website": "",
			"mailId": "test@test.com"
		  }
		},
		{
		  "companyId": 1,
		  "clientId": 9,
		  "clientName": "Nous info",
		  "description": "software company",
		  "tinNo": "1234565tin12",
		  "cstNo": "asf379450",
		  "serviceTaxNO": "serv-9938",
		  "eccNo": "eccNo2456789",
		  "cinNo": "cin007123",
		  "panNo": "Bnopm3456B",
		  "address": {
			"addressId": 11,
			"addressDesc": "nous OFFICE",
			"street1": "no 29 SVS",
			"street2": "KSL-II stage",
			"street3": "HSR layout",
			"country": "India",
			"state": "Karnataka",
			"city": "Bangalore",
			"location": "HSR Layout",
			"zipCode": "560021",
			"phoneNo": null,
			"mobileNo": "9448123456",
			"faxNo": "080-3111111111",
			"website": "",
			"mailId": "test@test.com"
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
		"clientName": "Nous info",
		"description": "software company",
		 "tinNo": "1234565tin12",
		  "cstNo": "asf379450",
		  "serviceTaxNO": "serv-9938",
		  "eccNo": "eccNo2456789",
		  "cinNo": "cin007123",
		  "panNo": "Bnopm3456B",
		"address": {
			"addressDesc": "nous OFFICE",
			"street1": "no 29 SVS",
			"street2": "KSL-II stage",
			"street3": "HSR layout",
			"country": "India",
			"state": "Karnataka",
			"city": "Bangalore",
			"location": "HSR Layout",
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