# Student Progress
Individual Progress for each program is stored with the student data and displayed on the showStudent view. This can be updated with a `put` request to the student endpoint. 


### Update
Route: `/api/student/:id`  
Method: `PUT`  
Parameters:  
* `id` is the 2 digit student id  

Example request body  
```javascript
    {
        "program_id": "5ec7f44c9c3109589539c9f4",
        "program_percentage": "46",
    }
```

Example reponse body
```javascript
    {
        "status": "ok",
        "student": {
                    "student_id": "5bb1495f63240ad534d40f6f",
                    "teacher": "43b1795f63240cd534940f2f",
                    "programs": [
                       { 
                         "program_id": "",
                         "program_percentage": "",
                       }
                    ]
                   }
    }
```
