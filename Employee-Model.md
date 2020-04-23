```
{
    "_id" : ObjectId("5ea10b2b999703239e75cb10"),
    "salary" : "10000",
    "role" : [ 
        "minister", 
        "accountant"
    ],
    "family" : [ 
        {
            "first" : "",
            "relationship" : "spouse",
            "deceased" : true,
            "_id" : "existing person id" // if the spouse is also an employee
        }, 
        {
            "first" : "",
            "relationship" : "son"
        }
    ],
    "person" : {
        "first" : "",
        "maritialStatus" : "married"
    },
    "details" : {
        "barId" : 12
    }
}
```