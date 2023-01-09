# [DELETE](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol#Request_methods)

***
***

### [`Backend-System::EmployeeControllerV2.deleteById()`](https://github.com/muhamed-hassan/system_integration_poc/blob/master/backend_system/src/main/java/poc/interfaces/rest/controllers/EmployeeControllerV2.java)

### [`Client-System::BaseClientV2.delete()`](https://github.com/muhamed-hassan/system_integration_poc/blob/master/client_system/src/main/java/poc/integration/clients/BaseClientV2.java)

- Controller: `EmployeeControllerV2`
- DELETE  `/v2/employees/{id}`
- Request:
  - Body: NONE
- Response:
  - Body: NONE
  - HttpStatus: 204 

> **Endpoint request example:**

```

```

> **Endpoint response example:**

```

```

***

### [`Backend-System::EmployeeControllerV2.doServerErrorWithDELETE()`](https://github.com/muhamed-hassan/system_integration_poc/blob/master/backend_system/src/main/java/poc/interfaces/rest/controllers/EmployeeControllerV2.java)

### [`Client-System::BaseClientV2.delete()`](https://github.com/muhamed-hassan/system_integration_poc/blob/master/client_system/src/main/java/poc/integration/clients/BaseClientV2.java)

- Controller: `EmployeeControllerV2`
- DELETE  `/v2/employees/server_error`
- Request:
  - Body: NONE
- Response:
  - Body: `{"error": "forced exception => doServerErrorWithDELETE()"}`
  - HttpStatus: 500

> **Endpoint request example:**

```

```

> **Endpoint response example:**

```

```

***

### [`Backend-System::EmployeeControllerV2.doOtherErrorWithDELETE()`](https://github.com/muhamed-hassan/system_integration_poc/blob/master/backend_system/src/main/java/poc/interfaces/rest/controllers/EmployeeControllerV2.java)

### [`Client-System::BaseClientV2.delete()`](https://github.com/muhamed-hassan/system_integration_poc/blob/master/client_system/src/main/java/poc/integration/clients/BaseClientV2.java)

- Controller: `EmployeeControllerV2`
- DELETE  `/v2/employees/other_error`
- Request:
  - Body: NONE
- Response:
  - Body: NONE
  - HttpStatus: 408

> **Endpoint request example:**

```

```

> **Endpoint response example:**

```

```