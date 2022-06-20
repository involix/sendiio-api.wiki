#### Add new webhook for sendiio events
----
_Add a webhook to subscribe for Sendiio events (new emails in list, unsubscribes, etc.)_

* **URL**

  /api/v1/webhook/add

* **Method:**

  `POST`

* **Data Params**

   **Required:**   
          `url=[string]`_(required)_    
          `email_added=[int]`_(optional. Available values: 1, 0)_    
          `opened=[int]`_(optional. Available values: 1, 0)_    
          `clicked=[int]`_(optional. Available values: 1, 0)_    
          `unsubscribed=[int]`_(optional. Available values: 1, 0)_    

* **Response Examples:**

  * **Code:** 200   
    **Content:** 
```json   
{
    "error": 0,
    "msg": "Webhook events successfully created/updated",
    "data": []
}
```  
   
   
  * **Code:** 401   
    **Content:** 
```json 
{
    "error": 1,
    "msg": "Validation errors",
    "errors": [
        "url": [
            "The url field is required."
        ]
    ],
    "data": []
}
``` 

#### Get all webhooks for Sendiio events
----
_Get all webhooks subscriptions for Sendiio events_

* **URL**

  /api/v1/webhook/get

* **Method:**

  `GET` 

* **Response Examples:**

  * **Code:** 200   
    **Content:** 
```json   
{
    "status": true,
    "msg": "OK",
    "data": [
        {
            "url": "http://example.com",
            "events": {
                "email_added": true,
                "clicked": false
            }
        }
    ],
    "error": 0
}
```  

#### Delete webhook for Sendiio events
----
_Delete webhook for Sendiio events_

* **URL**

  /api/v1/webhook/delete/{webhook_id}

* **Method:**

  `GET` 

* **Response Examples:**

  * **Code:** 200   
    **Content:** 
```json   
{
    "status": true,
    "msg": "Webhook successfully deleted.",
    "data": [],
    "error": 0
}
```  
