Two implementation methods
Should we go with separate employee and person objects with references
```
// region
{
    "_id": "id",
    "name": "patna",
    "tier": "zone",
    "ministries": [
        {
            "_id": "id",
            "name": "house church",
            "families": 100,
            "attendees": 200,
            "address": ""
        },
        {
            "_id": "id",
            "name": "timothy discipleship program",
            "attendees": 150,
            "address": ""            
        }
    ]
}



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
                "ministry_id": "id",
                "ministry_designation": "coordinator",
                "active": true // we don't want to hit mongodb limit of 16MB but we also want to keep audit history
                "from": "",
                "to: ""
            },
            {
                "region_id": "id",
                "ministry_id": "id",
                "ministry_designation": "helper",
                "active": true,
                "from": "",
                "to: ""
            },
            {
                "ministry_id": "id",
                "ministry_designation": "film show coordinator",
                "active": false,
                "from": "",
                "to: ""
            },
        ]
    },
    "testimony": "",
    "photos": [
        "id",
        "id"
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


// photo - check if s3 can be an option
{
    "_id": "id"
    "blob": "",
    "s3Url": ""
}
```

Or should we go with embedded person object in employee object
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