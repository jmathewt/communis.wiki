Two questions
Should we go with embedded person object in employee object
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

Or should we go with separate employee and person objects with references
```
// pastor  - person and employee
{
    "_id": 1,
    "family_id": "id",
    "first" : "",
    "deceased" : true,
    "employee": {
        "salary" : "10000",
        "role" : [ 
            "minister", 
            "accountant"
        ],
        "details" : {
            "barId" : 12
        },
        "ministries": [
            {
                "region_id": "id",
                "ministry_type": "coordinator"
            },
            {
                "region_id": "id",
                "ministry_type": "helper"
            },
            {
                "ministry_type": "film show coordinator"
            },
        ]
    },
    "testimony": "",
    "photos": [
        "blob",
        "blob"
    ]
}

// wife  - person
{
    "_id": 2,
    "family_id": "id",
    "first" : "",
    "deceased" : true
}

// son  - person
{
    "_id": 3,
    "family_id": "id",
    "first" : "",
    "deceased" : true
}


// family
{
    "_id": "id",
    "members": [
        {
            "id": "person_id",
            "relationship": "husband"
        },
        {
            "id": "person_id",
            "relationship": "spouse"
        },
        {
            "id": "person_id",
            "relationship": "son"
        }
    ]
}
```