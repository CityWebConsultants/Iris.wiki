<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

- [Entities](#entities)
  - [Registering an entity type in code](#registering-an-entity-type-in-code)
- [REST API](#rest-api)
  - [Fetching entities](#fetching-entities)
  - [Creating entities](#creating-entities)
  - [Editing entities](#editing-entities)
  - [Deleting entities](#deleting-entities)
  - [Managing authentication](#managing-authentication)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

<!-- @todo do authentication examples -->
<!-- @todo more explicitly explain use of auth token -->

## Entities

### Registering an entity type in code

## REST API

Iris provides a number of REST API endpoints - GET and POST requests - that are intended to help with automation of working with entities and allow Iris to be integrated with other software.

### Fetching entities

GET `/fetch`

Takes a query and returns as JSON all the found entities. Takes, as GET parameters, the same query object that `hook_entity_fetch` does.

### Creating entities

POST `/entity/create/:type`
where:

* `:type` is the name of the entity type 

Allows for the creation of entities. It takes the same entity object as `hook_entity_create` does.

### Editing entities

POST `/entity/edit/:type/:_id`
where:

* `:type` is the name of the entity type
* `:_id` is the unique entity ID (eid)

Allows for the editing of entities. It takes the same entity object as `hook_entity_edit` does.

### Deleting entities

POST `/entity/delete/:type/:eid`
where:

* `:type` is the name of the entity type
* `:eid` is the unique entity ID (eid)

Allows for deleting entities. It takes the same entity object as `hook_entity_delete`.

### Managing authentication

All API requests are authenticated using a credentials object included in the GET or POST as a JSON encoded object containing `userid` and `token`, like so:

```
{ "userid": "1", "token": "a6b5cd4e8e3db2c18a7b2ee2" }
```

To login via API:

POST `/api/login`
with parameters:
- username
- password

If successful, this will return the above auth object which is used for all further API requests. 

When using the API from external services, the 'credentials' need to be passed at the root level in all requests. An example of editing an entity in jQuery would be:

```

var editedEntity = {
  eid: 5,
  title: 'Entity title',
  field_description: 'Example description'
};

var credentials = {
  userid: 1,
  token: 'ho87yoho87o8w7eyrfdfvfj9'
};

// The entity edit API endpoint expects to receive the entity object, but we also include the credentials to this object before sending.

editedEntity.credentials = credentials;

jQuery.ajax({
  type: "POST",
  url: iris.server + '/entity/edit/group/' + $scope.currentGroup,
  data: groupEntity,
  success: function (data, status) {
    console.log(data, status);
  },
  error: function(jqXHR, status, errorThrown) {
    console.log(jqXHR, status);
  },
  dataType: 'json'
});
```