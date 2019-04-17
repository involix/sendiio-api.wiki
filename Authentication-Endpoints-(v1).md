NOTE: Each API request must be authorized with valid API token and secret. In order to authorize your requests 'token' and "secret" **headers** must be set. 
The only exceptions are endpoints that has '(public)' in their name.
   
   

***
  


#### Check credentials (public)
----
_Checks if specified api token and secret are valid and if account is active_   

* **URL**

  /api/v1/auth/check

* **Method:**

  `POST`

* **Data Params**

   **Required:**  
    `token=[string]`  
          `secret=[string]`

* **Response Examples:**

  * **Code:** 200   
    **Content:** 
```json   
{
    "error": 0,
    "msg": "ok",
    "errors": [],
    "data": {
        "user_id": 1
    }
}
```  
   
   
  * **Code:** 401   
    **Content:** 
```json 
{
    "error": 1,
    "msg": "validation errors",
    "errors": {
        "secret": [
            "The secret field is required."
        ],
        "token": [
            "The token field is required."
        ]
    },
    "data": []
}
``` 
   