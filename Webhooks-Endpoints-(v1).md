#### Add new webhook for sendiio events
----
_Add webhook for subscribing sendiio events(adding email to list, email unsubscribing and other)_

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