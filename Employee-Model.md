Two implementation methods
Should we go with separate employee and person objects with references
```
// events
{
    "_id": "",
    "region_id": "",
    "attendees": 200,
    "ministry_id": "",
    "ministers" [
        "person_id", "person_id"
    ],
    "expense": "",
    "funding": "",
    "sponsors": [
        {
            "sponsor_id": "id",
            "amount": ""
        },
        {
            "sponsor_id": "id",
            "amount": ""
        }
    ],
    "event_address": "" // this information will help if they rent a place for the event or if the church address changed and the event happened in the old church address
}

// region - country, state, zone, district, area, village
{
    "_id": "id", // region id
    "program": "India Missions", // or HMI
    "name": "patna",
    "tier": "zone",
    "address": "",
    "ministries": [
        {
            "_id": "id", // ministry id (TODO: CHECK IF THIS IS POSSIBLE)
            "type": "discipleship program",
            "frequency": "",
            "day": "",
            "start": "",
            "end": "",
            "ministers": [
                {
                    "_id": "person_id",
                    "designation": "area coordinator",
                    "active": true // we don't want to hit mongodb limit of 16MB but we also want to keep audit history
                    "from": "",
                    "to": ""
                },
                {
                    "_id": "person_id",
                    "designation": "pastor",
                    "active": true // we don't want to hit mongodb limit of 16MB but we also want to keep audit history
                    "from": "",
                    "to": ""
                }
            ]
        }
    ]
}


// ministry_type (ENUM)
{
    "_id": "discipleship program",
}  


// employee_type
{
    "_id": "area coordinator"
}


// person
{
    "_id": 1,
    "family_id": "id",
    "first" : "",
    "deceased" : true,
    "testimony": "",
    "photos": [
        "id",
        "id"
    ]
}

// employee
{
    "_id": "",
    "person_id": "",
    "salary" : "10000",
    "role" : [ 
        "minister", 
        "accountant"
    ],
    "details" : {
        "barId" : 12
    }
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


# Outstanding questoins
* [ ] Wouldn't it be more performant when an employee detail is within the person document.