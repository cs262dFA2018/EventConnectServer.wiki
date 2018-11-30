/users | GET
------------ | -------------
URL Params | None
Data Params | None
cURL Example | `curl --request GET https://calvincs262-fall2018-cs262d.appspot.com/eventconnect/v1/users`
Notes | None

/user/{id} | GET
------------ | -------------
URL Params | `id`: ID of the user
Data Params | None
cURL Example | `curl --request GET https://calvincs262-fall2018-cs262d.appspot.com/eventconnect/v1/user/1`
Notes | None

/user | POST
------------ | -------------
URL Params | None
Data Params | User in JSON format. See cURL example.
cURL Example | `curl --request POST --header "Content-Type: application/json" --data '{"username": "TestUser", "password": "TestPass"}' https://calvincs262-fall2018-cs262d.appspot.com/eventconnect/v1/user`
Notes | * username must be unique

/user/{id}/{token} | PUT
------------ | -------------
URL Params | `id`: the ID of the user to update<br>`token`: base64 encoded `username:password` using the old password and username
Data Params | User properties to update in JSON format. See cURL example.
cURL Example | `curl --request PUT --header "Content-Type: application/json" --data '{"password": "NewPassword"}' https://calvincs262-fall2018-cs262d.appspot.com/eventconnect/v1/user/1/VGVzdFVzZXI6VGVzdFBhc3MK`<br>This will update the description of the user with `UserID` of `1`
Notes | * To encode a string to base64 run `echo username:password \| base64` Ex: `TestUser:TestPass` in base64 is `VGVzdFVzZXI6VGVzdFBhc3MK`<br>* When setting cost, 0 is treated as a null value

/user/{id}/{token} | DELETE
------------ | -------------
URL Params | `id`: the ID of the user to delete<br>`token`: base64 encoded `username:password`
Data Params | None
cURL Example | `curl --request DELETE https://calvincs262-fall2018-cs262d.appspot.com/eventconnect/v1/user/1/VGVzdFVzZXI6VGVzdFBhc3MK`
Notes | * To encode a string to base64 run `echo username:password \| base64` Ex: `TestUser:TestPass` in base64 is `VGVzdFVzZXI6VGVzdFBhc3MK`