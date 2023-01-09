# [POST](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol#Request_methods)

***
***

### [`Backend-System::EmployeeControllerV2.save()`](https://github.com/muhamed-hassan/system_integration_poc/blob/master/backend_system/src/main/java/poc/interfaces/rest/controllers/EmployeeControllerV2.java)

### [`Client-System::BaseClientV2.post()`](https://github.com/muhamed-hassan/system_integration_poc/blob/master/client_system/src/main/java/poc/integration/clients/BaseClientV2.java)

- Controller: `EmployeeControllerV2`
- POST  `/v2/employees`
- Request:
  - Body: `{name: text, title: text}`
  - Headers:
    - Content-Type: `application/json`
- Response:
  - HttpStatus: 201 

> **Endpoint request example:**

```

```

> **Endpoint response example:**

```

```

***

### [`Backend-System::EmployeeControllerV2.doServerErrorWithPOST()`](https://github.com/muhamed-hassan/system_integration_poc/blob/master/backend_system/src/main/java/poc/interfaces/rest/controllers/EmployeeControllerV2.java)

### [`Client-System::BaseClientV2.post()`](https://github.com/muhamed-hassan/system_integration_poc/blob/master/client_system/src/main/java/poc/integration/clients/BaseClientV2.java)

- Controller: `EmployeeControllerV2`
- POST  `/v2/employees/server_error`
- Request:
  - Body: NewEmployee `{name: text, title: text}`
  - Request Headers:
    - Content-Type: `application/json`
- Response:
  - Body: `{"error": "forced exception => doServerErrorWithPOST()"}`
  - HttpStatus: 500

***

### [`Backend-System::EmployeeControllerV2.doOtherErrorWithPOST()`](https://github.com/muhamed-hassan/system_integration_poc/blob/master/backend_system/src/main/java/poc/interfaces/rest/controllers/EmployeeControllerV2.java)

### [`Client-System::BaseClientV2.post()`](https://github.com/muhamed-hassan/system_integration_poc/blob/master/client_system/src/main/java/poc/integration/clients/BaseClientV2.java)

- Controller: `EmployeeControllerV2`
- POST  `/v2/employees/other_error`
- Request:
  - Body: NewEmployee `{name: text, title: text}`
  - Request Headers:
    - Content-Type: `application/json`
- Response:
  - Body: NONE
  - HttpStatus: 408
