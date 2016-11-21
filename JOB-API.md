## Create Job for Misc job
### API :POST /api/job
### Request
	{
		"companyId":1,
		"clientId":null,
		"jobDate":"2016-11-11",
		"jobPurpose":"collect report",
		"serPerId":4,
		"otherClientName":"flipkart",
		"location":"Kormangala"
	}

## GET Job for Misc job
### API :GET /api/job
	{
	  "statusCode": 1,
	  "msg": "SUCCESS",
	  "jobs": [
		{
		  "jobId": 1,
		  "clientId": null,
		  "jobDate": "11/11/2016 05:30:00",
		  "jobPurpose": "collect report",
		  "serPerId": {
			"userId": 4,
			"userName": "anand123",
			"name": "anand"
		  },
		  "otherClientName": "flipkart",
		  "location": "Kormangala",
		  "remarks": null,
		  "status": "NEW",
		  "entryBy": "vinayak123",
		  "entryDate": "19/11/2016 06:24:41",
		  "updatedBy": null,
		  "updateDate": null
		},
		{
		  "jobId": 2,
		  "clientId": null,
		  "jobDate": "11/11/2016 05:30:00",
		  "jobPurpose": "collect report",
		  "serPerId": {
			"userId": 3,
			"userName": "vinayak.s.mumbai+4@gmail.com",
			"name": "vinayak4"
		  },
		  "otherClientName": "flipkart",
		  "location": "Kormangala",
		  "remarks": "client is not available",
		  "status": "COMPLETE",
		  "entryBy": "vinayak123",
		  "entryDate": "19/11/2016 06:27:42",
		  "updatedBy": "vinayak.s.mumbai+4@gmail.com",
		  "updateDate": "22/11/2016 01:54:49"
		}
	  ]
	}
## Update Job
### API PUT /api/job		
		Admin can update All fields
		SERVICE Engineer can update only remarks and status fields.
		possible staus value are:  NEW,COMPLETE,CANCEL,INPROGRESS
### Request
	{
		"jobId": 2,
		"clientId":null,
		"jobDate":"2016-11-11",
		"jobPurpose":"collect report",
		"serPerId":3,
		"otherClientName":"flipkart",
		"location":"Kormangala",
		"remarks": "client is not available",    
		"status":"COMPLETE"
	}
### Response
	{
	  "statusCode": 1,
	  "msg": "SUCCESS"
	}