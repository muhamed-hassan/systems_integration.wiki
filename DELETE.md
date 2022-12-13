# [DELETE](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol#Request_methods)

***
***

- DELETE  /v2/employees/{id}
- Request:
  - Body: 
    - NONE
- Response:
  - Body: NONE
  - HttpStatus: 204 

[Example from Backend System](https://github.com/muhamed-hassan/system_integration_poc/blob/master/backend_system/src/main/java/poc/interfaces/rest/controllers/EmployeeControllerV2.java#L112)

[Example from Client System](https://github.com/muhamed-hassan/system_integration_poc/blob/master/client_system/src/main/java/poc/integration/clients/BaseClientV2.java#L44)

***

- DELETE  /v2/employees/client_error
- Request:
  - Body: 
    - NONE
- Response:
  - Body: NONE
  - HttpStatus: 400

[Example from Backend System](https://github.com/muhamed-hassan/system_integration_poc/blob/master/backend_system/src/main/java/poc/interfaces/rest/controllers/EmployeeControllerV2.java#L118)

[Example from Client System](https://github.com/muhamed-hassan/system_integration_poc/blob/master/client_system/src/main/java/poc/integration/clients/BaseClientV2.java#L44)

***

- DELETE  /v2/employees/server_error
- Request:
  - Body: 
    - NONE
- Response:
  - Body: NONE
  - HttpStatus: 500

[Example from Backend System](https://github.com/muhamed-hassan/system_integration_poc/blob/master/backend_system/src/main/java/poc/interfaces/rest/controllers/EmployeeControllerV2.java#L123)

[Example from Client System](https://github.com/muhamed-hassan/system_integration_poc/blob/master/client_system/src/main/java/poc/integration/clients/BaseClientV2.java#L44)

***

- DELETE  /v2/employees/other_error
- Request:
  - Body: 
    - NONE
- Response:
  - Body: NONE
  - HttpStatus: 408

[Example from Backend System](https://github.com/muhamed-hassan/system_integration_poc/blob/master/backend_system/src/main/java/poc/interfaces/rest/controllers/EmployeeControllerV2.java#L128)

[Example from Client System](https://github.com/muhamed-hassan/system_integration_poc/blob/master/client_system/src/main/java/poc/integration/clients/BaseClientV2.java#L44)
