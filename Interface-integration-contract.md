# It's nice to have a look [here](https://github.com/muhamed-hassan/rmm).

***
***
***

# [GET](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol#Request_methods) 

- GET  /v2/employees/{id}
- Request:
  - Body: 
    - NONE
- Response:
  - Body: SavedEmployee `{id: int32, name: text, title: text}`
  - HttpStatus: 200

[Example from Backend System](https://github.com/muhamed-hassan/system_integration_poc/blob/master/backend_system/src/main/java/poc/interfaces/rest/controllers/EmployeeControllerV2.java#L40)

[Example from Client System](https://github.com/muhamed-hassan/system_integration_poc/blob/master/client_system/src/main/java/poc/integration/clients/BaseClientV2.java#L21)

***

- GET  /v2/employees
- Request:
  - Query String: pageNumber=pageNumberValue[int32]&pageSize=pageSizeValue[int32]
  - Body: 
    - NONE
- Response:
  - Body: List of SavedEmployee `[{id: int32, name: text, title: text}, ...]`
  - HttpStatus: 200

[Example from Backend System](https://github.com/muhamed-hassan/system_integration_poc/blob/master/backend_system/src/main/java/poc/interfaces/rest/controllers/EmployeeControllerV2.java#L50)

[Example from Client System](https://github.com/muhamed-hassan/system_integration_poc/blob/master/client_system/src/main/java/poc/integration/clients/BaseClientV2.java#L26)

***

- GET  /v2/employees/client_error
- Request:
  - Body: 
    - NONE
- Response:
  - Body: NONE
  - HttpStatus: 400

[Example from Backend System](https://github.com/muhamed-hassan/system_integration_poc/blob/master/backend_system/src/main/java/poc/interfaces/rest/controllers/EmployeeControllerV2.java#L66)

[Example from Client System](https://github.com/muhamed-hassan/system_integration_poc/blob/master/client_system/src/main/java/poc/integration/clients/BaseClientV2.java#L31)

***

- GET  /v2/employees/server_error
- Request:
  - Body: 
    - NONE
- Response:
  - Body: NONE
  - HttpStatus: 500

[Example from Backend System](https://github.com/muhamed-hassan/system_integration_poc/blob/master/backend_system/src/main/java/poc/interfaces/rest/controllers/EmployeeControllerV2.java#L71)

[Example from Client System](https://github.com/muhamed-hassan/system_integration_poc/blob/master/client_system/src/main/java/poc/integration/clients/BaseClientV2.java#L31)

***

- GET  /v2/employees/other_error
- Request:
  - Body: 
    - NONE
- Response:
  - Body: NONE
  - HttpStatus: 408

[Example from Backend System](https://github.com/muhamed-hassan/system_integration_poc/blob/master/backend_system/src/main/java/poc/interfaces/rest/controllers/EmployeeControllerV2.java#L76)

[Example from Client System](https://github.com/muhamed-hassan/system_integration_poc/blob/master/client_system/src/main/java/poc/integration/clients/BaseClientV2.java#L31)

***
***

# [POST](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol#Request_methods)

- POST  /v2/employees
- Request:
  - Body: 
    - NewEmployee `{name: text, title: text}`
- Response:
  - Body: NONE
  - HttpStatus: 201 

[Example from Backend System](https://github.com/muhamed-hassan/system_integration_poc/blob/master/backend_system/src/main/java/poc/interfaces/rest/controllers/EmployeeControllerV2.java#L84)

[Example from Client System](https://github.com/muhamed-hassan/system_integration_poc/blob/master/client_system/src/main/java/poc/integration/clients/BaseClientV2.java#L37)

***

- POST  /v2/employees/client_error
- Request:
  - Body: 
    - NewEmployee `{name: text, title: text}`
- Response:
  - Body: NONE
  - HttpStatus: 400

[Example from Backend System](https://github.com/muhamed-hassan/system_integration_poc/blob/master/backend_system/src/main/java/poc/interfaces/rest/controllers/EmployeeControllerV2.java#L94)

[Example from Client System](https://github.com/muhamed-hassan/system_integration_poc/blob/master/client_system/src/main/java/poc/integration/clients/BaseClientV2.java#L37)

***

- POST  /v2/employees/server_error
- Request:
  - Body: 
    - NewEmployee `{name: text, title: text}`
- Response:
  - Body: NONE
  - HttpStatus: 500

[Example from Backend System](https://github.com/muhamed-hassan/system_integration_poc/blob/master/backend_system/src/main/java/poc/interfaces/rest/controllers/EmployeeControllerV2.java#L99)

[Example from Client System](https://github.com/muhamed-hassan/system_integration_poc/blob/master/client_system/src/main/java/poc/integration/clients/BaseClientV2.java#L37)

***

- POST  /v2/employees/other_error
- Request:
  - Body: 
    - NewEmployee `{name: text, title: text}`
- Response:
  - Body: NONE
  - HttpStatus: 408

[Example from Backend System](https://github.com/muhamed-hassan/system_integration_poc/blob/master/backend_system/src/main/java/poc/interfaces/rest/controllers/EmployeeControllerV2.java#L104)

[Example from Client System](https://github.com/muhamed-hassan/system_integration_poc/blob/master/client_system/src/main/java/poc/integration/clients/BaseClientV2.java#L37)

***
***

# [DELETE](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol#Request_methods)

TODO ...
