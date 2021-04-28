***
**Get list of broadcasts**

***

* **URL**

  /api/v1/broadcasts

* **Method:**

  `GET`

* **Response Examples:**

    * **Code:** 200                                                                                                                             
    **Content:**

      ```
      {                                                                                                                                              
        "error": 0,
        "msg": "OK",
        "errors": [],
        "data": [
            "broadcasts": [
             {
                "id": 412,
                "parent_broadcast": null,
                "name": "Example Broadcast",
                "subject": "Hello! It is example broadcast!",
                "send_to_type": "lists",
                "sender_name": "Alex",
                "text": "Broadcast content",
                "owner_id": 1,
                "from_type": "elite",
                "from_email": "example@email.com",
                "from_account_id": 11,
                "from_list_id": 128,
                "run_at": "2019-11-11 15:01:16",
                "timezone": null,
                "is_suspend": 0,
                "resend_hours": null,
                "resend_subject": null,
                "resend_subjects": null,
                "resend_text": null,
                "resend_count": null,
                "token": "v3OKjS6AaP48p1dnBEQDk5eu2TYwXCVIZqhJiMcbr0N9xmRozsEvGsO7XYMLgWTzIcVea5jirAtBq2dk43fonU8JK6RDwNlZF1my",
                "origin": "normal",
                "is_locked": null,
                "is_completed": 1,
                "is_failed": 0,
                "creation_completed": 1,
                "rescheduled": null,
                "target": "editor",
                "failed_limit_exceeded": null,
                "limit_per_day": null,
                "created_at": "2019-11-11 15:00:16",
                "updated_at": "2019-11-15 09:43:58"
            },
            {
                "id": 483,
                "parent_broadcast": null,
                "name": "test broadcast",
                "subject": "test broadcast subject",
                "send_to_type": "lists",
                "sender_name": "John",
                "text": "<p>TEXT</p>",
                "owner_id": 1,
                "from_type": "service",
                "from_email": "mail@example.com",
                "from_account_id": 98,
                "from_list_id": 243,
                "run_at": "2020-03-02 08:07:01",
                "timezone": null,
                "is_suspend": 0,
                "resend_hours": null,
                "resend_subject": null,
                "resend_subjects": null,
                "resend_text": null,
                "resend_count": null,
                "token": "4XvDZgRbwdGn0UBA2eqWcmzOh59xHPKtQNp6uV731ofIijCElav7VSCrGDZRhiKaxOegTYQJFyNpMdl1c8sXWuAzfHBoL2kUwnE6",
                "origin": "normal",
                "is_locked": null,
                "is_completed": 1,
                "is_failed": 0,
                "creation_completed": 1,
                "rescheduled": null,
                "target": "editor",
                "failed_limit_exceeded": null,
                "limit_per_day": null,
                "created_at": "2020-03-02 08:06:01",
                "updated_at": "2020-03-02 08:07:09"
            }
            ]
        ]
      }
      ```


***
**Create a new broadcast**

***
* **URL**

  /api/v1/broadcasts/create

* **Method:**

  `POST`

* **Data Params**

  **Required:**

     `name=[string]`_(required)_  
     `subject=[string]`_(required)_  
     `email_raw_content=[string]`_(required)_  
     `send_to_type=[string]`_(required, in: lists, tags)_  
     `from_type=[string]`_(required, in: 'smtp', 'service', 'elite', 'sendiio_elite')_  
     `from_list_id=[number]`_(required)_  
     `lists=[array]`_(required if send_to_type is lists)_  
     `tags=[array]`_(required if send_to_type is tags)_  
     `run_date_time=[string]`_(required if run_immediately not exists, timestamp in format 'Y-m-d H:i')_  
     `run_immediately =[string]`_(required if run_date_timenot exists)_  
     `sender_name=[string]`_(required)_  

* **Response Examples:**

    * **Code**: 200  
     **Content:**

      ```
       {
         "error": 0,
         "msg": "Broadcast successfully created",
         "data": {
           "broadcast_id": 701
         }
       }

      ```

    * **Code**: 401  
     **Content:**

      ```
       {
         "error": 1,
         "msg": "Validation errors",
         "errors": {
           "lists": [
             "The lists field is required."
           ]
         },
         "data": []
       }
      ```

***
**Edit a broadcast**

***
* **URL**

  /api/v1/broadcasts/{broadcast_id}/edit

* **Method:**

  `POST`

* **Data Params**

  **Required:**

     `name=[string]`  
     `subject=[string]`  
     `email_raw_content=[string]`  
     `send_to_type=[string]`_(in: lists, tags)_  
     `from_type=[string]`_(in: 'smtp', 'service', 'elite', 'sendiio_elite')_  
     `from_list_id=[number]`  
     `lists=[array]`_(required if send_to_type is exists and equal "lists")_  
     `tags=[array]`_(required if send_to_type is exists and equal "tags")_  
     `run_date_time=[string]`_(timestamp in format 'Y-m-d H:i')_  
     `run_immediately =[string]`  
     `sender_name=[string]`

* **Response Examples:**

    * **Code**: 200  
     **Content:**

      ```
       {
         "error": 0,
         "msg": "Broadcast was successfully edited",
         "data": {
           "broadcast_id": 701
         }
       }

      ```

    * **Code**: 401  
     **Content:**

      ```
       {
         "error": 1,
         "msg": "Validation errors",
         "errors": {
           "lists": [
             "The lists field is required."
           ]
         },
         "data": []
       }
      ```

***
**Delete a broadcast**

***
* **URL**

  /api/v1/broadcasts/{broadcast_id}/delete

* **Method:**

  `GET`

* **Response Examples:**

    * **Code**: 200  
     **Content:**

      ```
       {
         "error": 0,
         "msg": "Broadcast was successfully deleted",
         "data": {
         }
       }

      ```

    * **Code**: 401  
     **Content:**

      ```
       {
         "error": 1,
         "msg": "Validation errors",
         "errors": {
           "Unable to delete broadcast"
         },
         "data": []
       }
      ```

***
**Get broadcast statistic**

***
* **URL**

  /api/v1/broadcasts/{broadcast_id}/stats/{from?}/{to?}

* **Method:**

  `GET`

* **Response Examples:**

    * **Code**: 200  
     **Content:**

      ```
        {
          "error": 0,
          "msg": "OK",
          "errors": [],
          "data": [
          {
            "total": 3,
            "failed": 0,
            "sent": 3,
            "pending": 0,
            "bounced": 0,
            "reported": 0,
            "opened": 0,
            "clicked": 0,
            "opened_not_by_count": 0,
            "clicked_not_by_count": 0,
            "unsub": 0
          }
          ]
        }

      ```

    * **Code**: 401  
     **Content:**

      ```
       {
         "error": 1,
         "msg": "Validation errors",
         "errors": {
           "Sorry, there are no stats to show until broadcast starts."
         },
         "data": []
       }
      ```

