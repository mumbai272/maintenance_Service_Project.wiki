# Rest API Documentation
## Comapany Rest API
### GET: /api/company/{ComapanyId}?clientId=xxx
Return the company data for passed company id and client id.
#### Request: api/company/1?clintId=2
#### Response:
{
  "statusCode": 1,
  "msg": "SUCCESS",
  "data": {
    "companyId": 1,
    "clientId": 2,
    "clientName": "TRO",
    "description": "Trolion",
    "address": {
      "addressId": 2,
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
      "mobileNo": "9448123456",
      "faxNo": "080-3111111111",
      "website": "",
      "mailId": "test@test.com"
    }
  }
}



### POST:/api/company
Create new client data into system for passed companyId. 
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
#### Request:

{
"statusCode": 1
"msg": "Successfully created"
"data": null
}