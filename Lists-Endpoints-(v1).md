

***
  


#### Subscribe to a list (public)
----
_Subscribe to email or/and phone list and redirect to specified url_   

* **URL**

  /api/v1/lists/subscribe

* **Method:**

  `POST`

* **Data Params**

   **Required:**  
    `successfully_subscribed_url=[url]`  
          `already_subscribed_url=[url]`  
          `email_list_id=[url]`_(required if phone_list_id is not supplied)_   
          `phone_list_id=[url]`_(required if email_list_id is not supplied)_  
          `email=[string]`_(required if email_list_id is supplied)_  
          `phone=[string]`_(required if phone_list_id is supplied)_    

* **Response Examples:**    
     Redirect to supplied 'successfully_subscribed_url' or 'already_subscribed_url' 



***
  


#### Get Email List
----
_Ge email list details by id_   

* **URL**

  /api/v1/lists/email/{list_id}

* **Method:**

  `GET`


* **Response Examples:**

  * **Code:** 200   
    **Content:** 
```json   
{
    "error": 0,
    "msg": "OK",
    "errors": [],
    "data": {
        "list": {
            "id": 16,
            "owner_id": 1,
            "name": "test",
            "description": null,
            "notify_for_subscribe": 1,
            "sender_name": "TEST USER",
            "mail_from": null,
            "updated_at": "2019-04-15 14:47:09",
            "created_at": "2019-04-01 13:50:25"
        }
    }
}
```  
   
   
  * **Code:** 401   
    **Content:** 
```json 
{
    "error": 1,
    "msg": "Error",
    "errors": [
        "Specified list id does not exist"
    ],
    "data": []
}
``` 
   