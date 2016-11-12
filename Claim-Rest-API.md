### Apply for claim
This API is for Creating cliam expenses.
#### Request: Post /api/claim/form
	{
		"claimDate":"2016-10-01",
		"claimStartDate":"2016-10-01",
		"claimEndDate":"2016-10-02",
		"claimAmount":200,
		"particulars":"Collect the payment from client"
	}

#### Header
    Content-Type : For sending the json data pass application/json   
    token : Get token value on successful login, pass that.
    Accept : For getting the json data pass application/json  

#### Response:
	{
	  "statusCode": 1,
	  "msg": "SUCCESS",
	  "id": 2
    }
	
### Claim conveyance expense
This API is to Claim conveyance expense.  
#### Request: Post /api/claim/conveyance/expense
	{
		"claimId":2,
		"expenseDate":"2016-10-01",
		"travelFrom":"Kudlu Gate",
		"travelTo":"HSR layout",
		"modeOfTransport":"BUS",
		"claimAmount":50
	}
#### Header
    Content-Type : For sending the json data pass application/json   
    token : Get token value on successful login, pass that.
    Accept : For getting the json data pass application/json  

#### Response:
	{
	  "statusCode": 1,
	  "msg": "SUCCESS",
	  "id": 2
	}
	
### claim business development expense
This API is to claim business development expense.  
#### Request: Post /api/claim/conveyance/expense
    {
		"claimId":1,
		"expenseDate":"2016-10-01",
		"guest":"Anand(Client)",
		"particulars":"team lunch",
		"billNumber":"1234",
		"billDate":"2016-10-01",
		"claimAmount":1000
	}
#### Header
    Content-Type : For sending the json data pass application/json   
    token : Get token value on successful login, pass that.
    Accept : For getting the json data pass application/json  

#### Response:
	{
	  "statusCode": 1,
	  "msg": "SUCCESS",
	  "id": 2
	}
	
### claim miscellaneous expense
This API is to claim miscellaneous development expense.  
#### Request: Post /api/claim/misc/expense
    {
		"claimId":1,
		"expenseDate":"2016-10-01",
	    "particulars":"parking bill",
		"billNumber":"1234",
		"billDate":"2016-10-01",
		"claimAmount":10
	}
#### Header
    Content-Type : For sending the json data pass application/json   
    token : Get token value on successful login, pass that.
    Accept : For getting the json data pass application/json  

#### Response:
	{
	  "statusCode": 1,
	  "msg": "SUCCESS",
	  "id": 4
	}
