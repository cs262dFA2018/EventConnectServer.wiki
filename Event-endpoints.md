/events | GET
------------ | -------------
URL Params | None
Data Params | None
cURL Example | `curl --request GET https://calvincs262-fall2018-cs262d.appspot.com/eventconnect/v1/events`
Notes | None

/event/{id} | GET
------------ | -------------
URL Params | `id`: ID of the event
Data Params | None
cURL Example | `curl --request GET https://calvincs262-fall2018-cs262d.appspot.com/eventconnect/v1/event/1`
Notes | None

/event/{token} | POST
------------ | -------------
URL Params | `token`: base64 encoded `username:password`
Data Params | Event in JSON format. See cURL example.
cURL Example | `curl --request POST --header "Content-Type: application/json" --data '{"title": "Example Event", "description": "Example Event Description", "time": "1970-01-01T00:00:00.000Z", "location": "Example Location", "cost": 1.00, "threshold": 1, "capacity": 10, "category": "ExampleCategory"}' https://calvincs262-fall2018-cs262d.appspot.com/eventconnect/v1/event/VGVzdFVzZXI6VGVzdFBhc3MK`
Notes | * The user must exist in the users table<br>* To encode a string to base64 run `echo username:password \| base64` Ex: `TestUser:TestPass` in base64 is `VGVzdFVzZXI6VGVzdFBhc3MK`

/event/{id}/join/{token} | PUT
------------ | -------------
URL Params | `id`: the ID of the event to join<br>`token`: base64 encoded `username:password`
Data Params | None
cURL Example | `curl --request PUT https://calvincs262-fall2018-cs262d.appspot.com/eventconnect/v1/event/1/join/VGVzdFVzZXI6VGVzdFBhc3MK`
Notes | * To encode a string to base64 run `echo username:password \| base64` Ex: `TestUser:TestPass` in base64 is `VGVzdFVzZXI6VGVzdFBhc3MK`

/event/{id}/{token} | PUT
------------ | -------------
URL Params | `id`: the ID of the event to update<br>`token`: base64 encoded `username:password`
Data Params | Event properties to update in JSON format. See cURL example.
cURL Example | `curl --request PUT --header "Content-Type: application/json" --data '{"description": "Updated Example Event Description"}' https://calvincs262-fall2018-cs262d.appspot.com/eventconnect/v1/event/1/VGVzdFVzZXI6VGVzdFBhc3MK`<br>This will update the description of the Event with `EventID` of `1`
Notes | * To encode a string to base64 run `echo username:password \| base64` Ex: `TestUser:TestPass` in base64 is `VGVzdFVzZXI6VGVzdFBhc3MK`<br>* When setting cost, 0 is treated as a null value<br>* To set the cost to 0 set cost to a negative value in the JSON data

/event/{id}/{token} | DELETE
------------ | -------------
URL Params | `id`: the ID of the event to delete<br>`token`: base64 encoded `username:password`
Data Params | None
cURL Example | `curl --request DELETE https://calvincs262-fall2018-cs262d.appspot.com/eventconnect/v1/event/1/VGVzdFVzZXI6VGVzdFBhc3MK`
Notes | * To encode a string to base64 run `echo username:password \| base64` Ex: `TestUser:TestPass` in base64 is `VGVzdFVzZXI6VGVzdFBhc3MK`