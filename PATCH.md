# [PATCH](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol#Request_methods)

***
***

- PATCH  /v2/employees/{id}
- Request:
  - Body: 
    - NewEmployee `{name: text, title: text}`
- Response:
  - Body: NONE
  - HttpStatus: 204 

[Example from Backend System](https://github.com/muhamed-hassan/system_integration_poc/blob/master/backend_system/src/main/java/poc/interfaces/rest/controllers/EmployeeControllerV2.java#L136)

[Example from Client System](https://github.com/muhamed-hassan/system_integration_poc/blob/master/client_system/src/main/java/poc/integration/clients/BaseClientV2.java#L50)

***

- PATCH  /v2/employees/client_error
- Request:
  - Body: 
    - NewEmployee `{name: text, title: text}`
- Response:
  - Body: NONE
  - HttpStatus: 400

[Example from Backend System](https://github.com/muhamed-hassan/system_integration_poc/blob/master/backend_system/src/main/java/poc/interfaces/rest/controllers/EmployeeControllerV2.java#L146)

[Example from Client System](https://github.com/muhamed-hassan/system_integration_poc/blob/master/client_system/src/main/java/poc/integration/clients/BaseClientV2.java#L50)

***

- PATCH  /v2/employees/server_error
- Request:
  - Body: 
    - NewEmployee `{name: text, title: text}`
- Response:
  - Body: NONE
  - HttpStatus: 500

[Example from Backend System](https://github.com/muhamed-hassan/system_integration_poc/blob/master/backend_system/src/main/java/poc/interfaces/rest/controllers/EmployeeControllerV2.java#L151)

[Example from Client System](https://github.com/muhamed-hassan/system_integration_poc/blob/master/client_system/src/main/java/poc/integration/clients/BaseClientV2.java#L50)

***

- PATCH  /v2/employees/other_error
- Request:
  - Body: 
    - NewEmployee `{name: text, title: text}`
- Response:
  - Body: NONE
  - HttpStatus: 408

[Example from Backend System](https://github.com/muhamed-hassan/system_integration_poc/blob/master/backend_system/src/main/java/poc/interfaces/rest/controllers/EmployeeControllerV2.java#L156)

[Example from Client System](https://github.com/muhamed-hassan/system_integration_poc/blob/master/client_system/src/main/java/poc/integration/clients/BaseClientV2.java#L50)
