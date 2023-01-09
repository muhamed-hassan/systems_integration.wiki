# [PUT](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol#Request_methods)

***
***

## Happy Scenario:

### [`Backend-System::EmployeeControllerV2.updateById()`](https://github.com/muhamed-hassan/system_integration_poc/blob/master/backend_system/src/main/java/poc/interfaces/rest/controllers/EmployeeControllerV2.java)

### [`Client-System::BaseClientV2.put()`](https://github.com/muhamed-hassan/system_integration_poc/blob/master/client_system/src/main/java/poc/integration/clients/BaseClientV2.java)

- Controller: `EmployeeControllerV2`
- PUT  `/v2/employees/{id}`
- Request:
  - Body: NewEmployee `{name: text, title: text}`
  - Request Headers:
    - Content-Type: `application/json`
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

## Negative Scenario:

### [`Backend-System::EmployeeControllerV2.updateById()`](https://github.com/muhamed-hassan/system_integration_poc/blob/master/backend_system/src/main/java/poc/interfaces/rest/controllers/EmployeeControllerV2.java)

### [`Client-System::BaseClientV2.put()`](https://github.com/muhamed-hassan/system_integration_poc/blob/master/client_system/src/main/java/poc/integration/clients/BaseClientV2.java)

- Controller: `EmployeeControllerV2`
- PUT  `/v2/employees/{id}`
- Request:
  - Body: NewEmployee `{name: text, title: text}`
  - Request Headers:
    - Content-Type: `application/json`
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

### [`Backend-System::EmployeeControllerV2.doServerErrorWithPUT()`](https://github.com/muhamed-hassan/system_integration_poc/blob/master/backend_system/src/main/java/poc/interfaces/rest/controllers/EmployeeControllerV2.java)

### [`Client-System::BaseClientV2.put()`](https://github.com/muhamed-hassan/system_integration_poc/blob/master/client_system/src/main/java/poc/integration/clients/BaseClientV2.java)

- Controller: `EmployeeControllerV2`
- PUT  `/v2/employees/server_error`
- Request:
  - Body: NewEmployee `{name: text, title: text}`
  - Request Headers:
    - Content-Type: `application/json`
- Response:
  - Body: `{"error": "forced exception => doServerErrorWithPUT()"}`
  - HttpStatus: 500

> **Endpoint request example:**

```

```

> **Endpoint response example:**

```

```

***

### [`Backend-System::EmployeeControllerV2.doOtherErrorWithPUT()`](https://github.com/muhamed-hassan/system_integration_poc/blob/master/backend_system/src/main/java/poc/interfaces/rest/controllers/EmployeeControllerV2.java)

### [`Client-System::BaseClientV2.put()`](https://github.com/muhamed-hassan/system_integration_poc/blob/master/client_system/src/main/java/poc/integration/clients/BaseClientV2.java)

- Controller: `EmployeeControllerV2`
- PUT  `/v2/employees/other_error`
- Request:
  - Body: NewEmployee `{name: text, title: text}`
  - Request Headers:
    - Content-Type: `application/json`
- Response:
  - Body: NONE
  - HttpStatus: 408

> **Endpoint request example:**

```

```

> **Endpoint response example:**

```

```