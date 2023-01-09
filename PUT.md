# [PUT](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol#Request_methods)

***
***

## Happy Scenario:

### [`Backend-System::EmployeeControllerV2.updateById()`](https://github.com/muhamed-hassan/system_integration_poc/blob/master/backend_system/src/main/java/poc/interfaces/rest/controllers/EmployeeControllerV2.java)

### [`Client-System::BaseClientV2.put()`](https://github.com/muhamed-hassan/system_integration_poc/blob/master/client_system/src/main/java/poc/integration/clients/BaseClientV2.java)

- Controller: `EmployeeControllerV2`
- PUT  `/v2/employees/{id}`
  - id => int32
- Request:
  - Body: `{name: text, title: text}`
  - Headers:
    - Content-Type: `application/json`
- Response:
  - HttpStatus: 204 

> **Endpoint request example:**

```
curl --verbose --data '{ "name": "john smith", "title": "HR Officer" }' --header "Content-Type: application/json" --request PUT http://localhost:8080/v2/employees/1
```

> **Endpoint response example:**

```
> PUT /v2/employees/1 HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.83.1
> Accept: */*
> Content-Type: application/json
> Content-Length: 47
>

< HTTP/1.1 204 No Content
< Server: Apache-Coyote/1.1
< Date: Mon, 09 Jan 2023 07:57:40 GMT
```

***

## Negative Scenario:

### [`Backend-System::EmployeeControllerV2.updateById()`](https://github.com/muhamed-hassan/system_integration_poc/blob/master/backend_system/src/main/java/poc/interfaces/rest/controllers/EmployeeControllerV2.java)

### [`Client-System::BaseClientV2.put()`](https://github.com/muhamed-hassan/system_integration_poc/blob/master/client_system/src/main/java/poc/integration/clients/BaseClientV2.java)

- Controller: `EmployeeControllerV2`
- PUT  `/v2/employees/{id}`
  - id => int32
- Request:
  - Body: `{name: text, title: text}`
  - Headers:
    - Content-Type: `application/json`
- Response:
  - HttpStatus: 400

> **Endpoint request example:**

```
curl --verbose --data '{ "name": "", "title": "HR Officer" }' --header "Content-Type: application/json" --request PUT http://localhost:8080/v2/employees/1
```

> **Endpoint response example:**

```
> PUT /v2/employees/1 HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.83.1
> Accept: */*
> Content-Type: application/json
> Content-Length: 37
>

< HTTP/1.1 400 Bad Request
< Server: Apache-Coyote/1.1
< Content-Type: application/json;charset=UTF-8
< Transfer-Encoding: chunked
< Date: Mon, 09 Jan 2023 07:58:50 GMT
< Connection: close
< {"error":"name is required"}
```

***

### [`Backend-System::EmployeeControllerV2.doServerErrorWithPUT()`](https://github.com/muhamed-hassan/system_integration_poc/blob/master/backend_system/src/main/java/poc/interfaces/rest/controllers/EmployeeControllerV2.java)

### [`Client-System::BaseClientV2.put()`](https://github.com/muhamed-hassan/system_integration_poc/blob/master/client_system/src/main/java/poc/integration/clients/BaseClientV2.java)

- Controller: `EmployeeControllerV2`
- PUT  `/v2/employees/server_error`
- Request:
  - Body: `{name: text, title: text}`
  - Headers:
    - Content-Type: `application/json`
- Response:
  - Body: `{error: text}`
  - HttpStatus: 500

> **Endpoint request example:**

```
curl --verbose --data '{ "name": "john smith", "title": "HR Officer" }' --header "Content-Type: application/json" --request PUT http://localhost:8080/v2/employees/server_error
```

> **Endpoint response example:**

```
> PUT /v2/employees/server_error HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.83.1
> Accept: */*
> Content-Type: application/json
> Content-Length: 47
>

< HTTP/1.1 500 Internal Server Error
< Server: Apache-Coyote/1.1
< Content-Type: application/json;charset=UTF-8
< Transfer-Encoding: chunked
< Date: Mon, 09 Jan 2023 08:02:30 GMT
< Connection: close
< {"error":"forced exception => doServerErrorWithPUT()"}
```

***

### [`Backend-System::EmployeeControllerV2.doOtherErrorWithPUT()`](https://github.com/muhamed-hassan/system_integration_poc/blob/master/backend_system/src/main/java/poc/interfaces/rest/controllers/EmployeeControllerV2.java)

### [`Client-System::BaseClientV2.put()`](https://github.com/muhamed-hassan/system_integration_poc/blob/master/client_system/src/main/java/poc/integration/clients/BaseClientV2.java)

- Controller: `EmployeeControllerV2`
- PUT  `/v2/employees/other_error`
- Request:
  - Body: `{name: text, title: text}`
  - Headers:
    - Content-Type: `application/json`
- Response:
  - HttpStatus: 408

> **Endpoint request example:**

```

```

> **Endpoint response example:**

```

```