## API Endpoints using User Stories

### Person and Family Flow

* Add new pastor joins and is added in to the system through. The person does not yet have a family object associated with them.

```
/person POST

{
  details...
}
```

* The pastor gets married and now has a family and wants to add his wife in to the page. He goes to his person detail page, clicks on new family button to create the family and associated himself to it

```
/family POST

{
  name: "",
  members: [
    {
       person_id: "",
       relationship: ""
    }
  ]
}
```

* The pastor now adds a new person and links them to the family at the same time. They again go to their person detail page and now click on "add family member" button. They are redirected to add person page with some additional options like family id auto populated along with relationship dropdown. This creates the person in the backend along with link them to the given family.

```
/family/<id>/person POST

{
  family_id: "",
  person: {
    details...
  }
}
```

* The pastor now wants to view the details of his family and goes to his person detail page. The page makes a call to the person and since the person has a family id field in it make another call to fetch family detail page.

```
/person/<id> GET
/family/<id> GET
```