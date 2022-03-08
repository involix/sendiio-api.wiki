#### Add new webhook for sendiio events
----
_Add webhook for subscribing sendiio events(adding email to list, email unsubscribing and other)_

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

