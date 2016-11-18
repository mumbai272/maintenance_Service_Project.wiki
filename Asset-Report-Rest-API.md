### Create Asset Report
This API is for Creating Report
#### Request: Post /api/assetlog/report
	{
		"companyId":1,
		"clientId":2
		"reportNo":"report_1"
		"logId":1,
		"contactPerson":"Chethan",
		"warranty":"T",
		"chargeble":"F",
		"problemAttened":"Dhoutdown issue",
		"serviceDetails":"Battery not working",
		"serEngRemarks": "need to replace battery",
		"fallowUpAction":"Contact sales team for new battery",
		"clientFallowUpAction":null,
		"clientRemarks":"",
		"clinetSign":""
	}

#### Header
    Content-Type : For sending the json data pass application/json   
    token : Get token value on successful login, pass that.
    Accept : For getting the json data pass application/json  

#### Response:
	{
	  "statusCode": 1,
	  "msg": "SUCCESS"
	}
	
### Get Asset Report Rest API
This API is to get the Report for logged ticket.  
#### Request: GET /api/assetlog/report/{logId} 	
	
#### Header
    Content-Type : For sending the json data pass application/json   
    token : Get token value on successful login, pass that.
    Accept : For getting the json data pass application/json  

#### Response:
	{
	  "statusCode": 1,
	  "msg": "SUCCESS",
	  "assetReport": {
		"reportId": 1,
		"reportNo": "report-1",
		"logId": 1,
		"reportedDateTime": "24/11/2016 12:30:00",
		"contactPerson": "Chethan",
		"warranty": "T",
		"chargeble": "F",
		"problemAttened": "shoutdown issue",
		"serviceDetails": "Battery not working",
		"serEngRemarks": "need to replace battery",
		"fallowUpAction": "Contact sales team for new battery",
		"clientFallowUpAction": null,
		"clientRemarks": "",
		"status": "A"
	  },
	  "reportLog": [
		{
		  "reportId": 1,
		  "serviceEngineer": 3,
		  "dateTime": "24/11/2016 12:30:00",
		  "timeIn": "24/11/2016 12:30:00",
		  "timeOut": "24/11/2016 03:30:00",
		  "travelTime": "02:30:20",
		  "status": "A",
		  "reason": "Testing update",
		  "actionToTake": null
		}
	  ],
	  "spares": {
		"statusCode": 1,
		"msg": "SUCCESS",
		"spares": [
		  {
			"spareId": 2,
			"reportId": 1,
			"spareNo": 3,
			"spaceName": "Scru",
			"chargeble": "F",
			"rate": 100,
			"quantity": 11,
			"amount": 1100,
			"otherAmout": 100,
			"dcNo": "dc-1",
			"dcdateTime": "24/11/2016 12:30:00"
		  },
		  {
			"spareId": 3,
			"reportId": 1,
			"spareNo": 2,
			"spaceName": "HD",
			"chargeble": "F",
			"rate": 100,
			"quantity": 10,
			"amount": 1000,
			"otherAmout": 100,
			"dcNo": "dc-1",
			"dcdateTime": "24/11/2016 12:30:00"
		  }
		],
		"spareTotal": 2300
	  },
	  "reportCharge": {
		"reportId": 1,
		"invoiceNo": "invoice-1",
		"invoiceDate": "13/11/2016 01:30:00",
		"serviceCharges": 200,
		"offHourCharges": 20,
		"hoidayCharges": 20,
		"toFroCharges": 50,
		"totalCharges": 290,
		"taxType": null,
		"taxPercentage": null,
		"taxAmount": 0,
		"spareAmount": null,
		"spareTaxType": null,
		"spareTaxPercentage": null,
		"spareTaxAmount": 0,
		"grandTotal": 290
	  }
	}
### Delete Asset Report Rest API
This API is to delete the Report for logged ticket.  
#### Request: DELETE /api/assetlog/report/{logId} 	
	
#### Header
    Content-Type : For sending the json data pass application/json   
    token : Get token value on successful login, pass that.
    Accept : For getting the json data pass application/json  

#### Response:
	{
	  "statusCode": 1,
	  "msg": "SUCCESS",
	}
### Update Asset Report API
This API is for updating the Report.
#### Request: PUT /api/assetlog/report
		reportId : is mandatory
	{
		"reportId":1,
	    "reportNo":"report-1",
		"contactPerson":"Chethan",
		"reportedDateTime":"24/11/2016 12:30:00",
		"warranty":"T",
		"chargeble":"F",
		"problemAttened":"shoutdown issue",
		"serviceDetails":"Battery not working",
		"serEngRemarks": "need to replace battery",
		"fallowUpAction":"Contact sales team for new battery",
		"clientFallowUpAction":null,
		"clientRemarks":""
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
### Create Asset Report log
This API is for Creating Report logs.
#### Request: Post /api/assetlog/report/log
	{
		"reportId": 1,
		"serviceEngineer":3,
		"dateTime":"24/11/2016 12:30:00",
		"timeIn":"24/11/2016 12:30:00",
		"timeOut":"24/11/2016 15:30:00",
		"travelTime":"02:30:30",
		"status":"A",
		"reason":"",
		"actionToTake":null
	}
#### Header
    Content-Type : For sending the json data pass application/json   
    token : Get token value on successful login, pass that.
    Accept : For getting the json data pass application/json  

#### Response:
	{
	  "statusCode": 1,
	  "msg": "SUCCESS"
	}
	
### Get Asset Report log Rest API
This API is to get the Report log for logid.  
#### Request: GET /api/assetlog/report/{logId} 	
	
#### Header
    Content-Type : For sending the json data pass application/json   
    token : Get token value on successful login, pass that.
    Accept : For getting the json data pass application/json  

#### Response:
	{
		  "statusCode": 1,
		  "msg": "SUCCESS",
		  "reportLog": [
			{
			  "reportId": 1,
			  "serviceEngineer": 3,
			  "dateTime": "24/11/2016 12:30:00",
			  "timeIn": "24/11/2016 12:30:00",
			  "timeOut": "24/11/2016 03:30:00",
			  "travelTime": "02:30:20",
			  "status": "A",
			  "reason": "Testing update",
			  "actionToTake": null
			}
		  ]
	}
	
### Delete Asset Report log Rest API
This API is to delete the Report for logged ticket.  
#### Request: DELETE /api/assetlog/report/{logId}/{serviceEnginnerId}	
	
#### Header
    Content-Type : For sending the json data pass application/json   
    token : Get token value on successful login, pass that.
    Accept : For getting the json data pass application/json  

#### Response:
	{
	  "statusCode": 1,
	  "msg": "SUCCESS",
	}
### Update Asset Report log API
This API is for updating the Report log.
#### Request: PUT /api/assetlog/report
		reportId : is mandatory
	{
		"reportId": 1,
		"serviceEngineer":3,
		"dateTime":"24/11/2016 12:30:00",
		"timeIn":"24/11/2016 12:30:00",
		"timeOut":"24/11/2016 15:30:00",
		"travelTime":"02:30:30",
		"status":"A",
		"reason":"",
		"actionToTake":null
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
### Create Report Spare
This API is for Creating Report spare. Add the spare for the report.
#### Request: Post /api/assetlog/report/spare
	{
		"reportId": 1,
		"spareNo":3,
		"spaceName":"Scru",
		"chargeble": "F",
		"rate":100.0,		
		"quantity":10,
		"otherAmout":100,
		"dcNo":"dc-1",
		"dcdateTime":"24/11/2016 12:30:00"		
	}
#### Header
    Content-Type : For sending the json data pass application/json   
    token : Get token value on successful login, pass that.
    Accept : For getting the json data pass application/json  

#### Response:
	{
	  "statusCode": 1,
	  "msg": "SUCCESS"
	}
	
### Get Report spare Rest API
This API is to get the all Spare used while fixing the logged ticket for logid.  
#### Request: GET /api/assetlog/report/spare/{logId} 	
	
#### Header
    Content-Type : For sending the json data pass application/json   
    token : Get token value on successful login, pass that.
    Accept : For getting the json data pass application/json  

#### Response:
	{
	  "statusCode": 1,
	  "msg": "SUCCESS",
	  "spares": [
		{
		  "spareId": 2,
		  "reportId": 1,
		  "spareNo": 3,
		  "spaceName": "Scru",
		  "chargeble": "F",
		  "rate": 100,
		  "quantity": 11,
		  "amount": 1100,
		  "otherAmout": 100,
		  "dcNo": "dc-1",
		  "dcdateTime": "24/11/2016 12:30:00"
		},
		{
		  "spareId": 3,
		  "reportId": 1,
		  "spareNo": 2,
		  "spaceName": "HD",
		  "chargeble": "F",
		  "rate": 100,
		  "quantity": 10,
		  "amount": 1000,
		  "otherAmout": 100,
		  "dcNo": "dc-1",
		  "dcdateTime": "24/11/2016 12:30:00"
		}
	  ],
	  "spareTotal": 2300
	}
	
### Delete Report spare Rest API
This API is to delete the Report spare for passed spareId.  
#### Request: DELETE /api/assetlog/report/spare/{spareId} 	
	
#### Header
    Content-Type : For sending the json data pass application/json   
    token : Get token value on successful login, pass that.
    Accept : For getting the json data pass application/json  

#### Response:
	{
	  "statusCode": 1,
	  "msg": "SUCCESS",
	}
### Update Report spare API
This API is for updating the Report spare.
#### Request: PUT /api/assetlog/report
		spareId : is mandatory
       {       
                "spareId":2,
		"reportId": 1,
		"spareNo":3,
		"spaceName":"Scru",
		"chargeble": "F",
		"rate":100.0,		
		"quantity":11,
		"otherAmout":100,
		"dcNo":"dc-1",
		"dcdateTime":"24/11/2016 12:30:00"
		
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
### Create Report Charges
This API is for Creating Report chareges.
#### Request: Post /api/assetlog/report/charges
	{
		"reportId": 1,
		"invoiceNo":"invoice-1",
		"invoiceDate":"13/11/2016 01:30:00",
		"serviceCharges":200,
		"offHourCharges":20,
		"hoidayCharges":20,
		"toFroCharges":50,
		"taxType":"service tax",
		"taxPercentage":10,
		"spareAmount":1200,
		"spareTaxType":"spare tax",
		"spareTaxPercentage":5
	}
#### Header
    Content-Type : For sending the json data pass application/json   
    token : Get token value on successful login, pass that.
    Accept : For getting the json data pass application/json  

#### Response:
	{
	  "statusCode": 1,
	  "msg": "SUCCESS"
	}
	
### Get Report Charges Rest API
This API is to get the Charges for report.  
#### Request: GET /api/assetlog/report/charges/{reportId}
	
#### Header
    Content-Type : For sending the json data pass application/json   
    token : Get token value on successful login, pass that.
    Accept : For getting the json data pass application/json  

#### Response:
	{
	  "statusCode": 1,
	  "msg": "SUCCESS",
	  "reportCharge": {
		"reportId": 1,
		"invoiceNo": "bill-001",
		"invoiceDate": "13/11/2016 02:30:00",
		"serviceCharges": 200,
		"offHourCharges": 20,
		"hoidayCharges": 20,
		"toFroCharges": 50,
		"totalCharges": 10,
		"taxType": "service tax",
		"taxPercentage": 10,
		"taxAmount": 30,
		"spareAmount": 1200,
		"spareTaxType": "spare tax",
		"spareTaxPercentage": 5,
		"spareTaxAmount": 60,
		"grandTotal": 1590
	  }
	}
	
### Delete Report Charges Rest API
This API is to delete the Report Charges for passed reportId.  
#### Request: DELETE /api/assetlog/report/charges/{reportId} 	
	
#### Header
    Content-Type : For sending the json data pass application/json   
    token : Get token value on successful login, pass that.
    Accept : For getting the json data pass application/json  

#### Response:
	{
	  "statusCode": 1,
	  "msg": "SUCCESS",
	}
### Update Report Charges API
This API is for updating the Report Charges.
#### Request: PUT /api/assetlog/report/charges
	reportId : is mandatory
		
	{
		"reportId": 1,
		"invoiceNo":"invoice-1",
		"invoiceDate":"13/11/2016 01:30:00",
		"serviceCharges":200,
		"offHourCharges":20,
		"hoidayCharges":20,
		"toFroCharges":50,
		"taxType":"service tax",
		"taxPercentage":10,
		"spareAmount":1200,
		"spareTaxType":"spare tax",
		"spareTaxPercentage":5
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
## For genarating invoice or report(PDF)
### API:/api/assetlog/report/1
Pass the report ID as path param. Report generation is possible if report status is in READY state. 
### Response
       {
	  "statusCode": -1,
	  "msg": "SUCCESS"
	}

##### IF status is other than DONE AND READY Status then response would be as below.
	{
	  "statusCode": -1,
	  "msg": "Not Ready to generate invoice"
	}

##### IF status is in DONE Status then response would be as below.
	{
	  "statusCode": -1,
	  "msg": "Already to invoice generated"
	}
	
## For Downloading invoice or report(PDF)
###API: /api/file/report/1
Once report is in done state then u can download the invoice.
### Response
PDF file will be downloaded