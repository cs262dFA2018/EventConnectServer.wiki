/events | GET
------------ | -------------
URL Params | None
Return data | {<br> "items": [<br>  {<br>   "id": 1<br>   "userId": 1,<br>   "title": "ExampleTitle",<br>   "description": "ExampleDesc",<br>   "time": "2019-01-01T00:00:00.000Z",<br>   "location": "ExampleLocation",<br>   "cost": 1.00,<br>   "threshold": 3,<br>   "capacity": 5,<br>   "category": "ExampleCategory",<br>   "count": 0<br>  }<br> ]<br>}
Example Call | `curl --request GET https://calvincs262-fall2018-cs262d.appspot.com/eventconnect/v1/events`