### Managing authentication

All API requests are authenticated using a credentials object included in the GET or POST as a JSON encoded object containing `userid` and `token`. To generate an access token:

POST `/api/login`
with parameters:


```{"username": YOURUSERNAME, "password": YOURPASSWORD}```


If successful, a new auth object will be returned which will be used to validate future requests.


```
{ "userid": "1", "token": "a6b5cd4e8e3db2c18a7b2ee2" }
```

A new authtoken is generated on every valid call to ```/api/login``` and legacy tokens remain valid until hard server reset.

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
  url: iris.server + '/entity/edit/group/5',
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

#### Authenticating via websockets when using on an external site

If you wish to authenticate a web socket connection to use a particular Iris userid you will need to use the API to make an access token and then send a pair event with a credentials object containing this data.

For example:

```JavaScript

iris.credentials = {
  "userid": YOURUSERID
  "token": YOURUSERTOKEN,
};

var socket = io(iris.server);

socket.on("connect", function () {

  if (iris.credentials.userid) {

    socket.emit('pair', {
      credentials: iris.credentials
    });

  } else {
    
    console.log("Anonymous connected with Iris")
    
  }

});

```