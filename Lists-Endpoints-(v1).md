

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