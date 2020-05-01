Two implementation methods
Should we go with separate employee and person objects with references




## Event Model

### Important Considerations
* The event model CAN store future events too. For example, a user might want to search the address of a VBS event that is going to happen two months from now. If we don't have a event records with future date, the user may get last years VBS record with (potentially) old address.
* A new entry should be made for each event (if three day VBS event then three entries)

```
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
    "from": "",
    "to": "",
    "start": "",
    "end": "",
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
```

## Region Model (region, country, state, zone, district, area, village)
```
{
    "_id": "id", // region id
    "program": "India Missions", // or HMI
    "name": "patna",
    "tier": "zone",
    "parent_id": "region_id",
    "children": ["region_id", "region_id"],
    "address_id": "",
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
```

### Ministry Use Story
* Person at Patna can be running a vbs, and have a church, and be coordinator at a discipleship program.

## Ministry Type
```
{
    "_id": "discipleship program",
    "category": "Medical/Outreach",
}  
```

## Employee Type
```
{
    "_id": "area coordinator"
}
```

## Person Model
```
{
    "_id": 1,
    "family_id": "id",
    "first" : "",
    "deceased" : true,
    "testimony": "",
    "address_id": "",
    "photos": [
        "id",
        "id"
    ]
}
````

## Employee Model
```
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
```

## Person Model (Wife)
```
{
    "_id": 2,
    "family_id": "id",
    "first" : "",
    "deceased" : true
}
```

## Person Model (Son)
```
{
    "_id": 3,
    "family_id": "id",
    "first" : "",
    "deceased" : true
}
```

## Family Model
```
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

## Photo Model
```
{
    "_id": "id"
    "blob": "",
    "s3Url": "" // check if s3 can be an option
}
```


# Outstanding questions
* [ ] Wouldn't it be more performant when an employee detail is within the person document.
* [ ] Address? Different collection? Required in Region, for sure. What about for person and family?