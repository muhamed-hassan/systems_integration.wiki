# [POST](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol#Request_methods)

***
***

## Happy Scenario:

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
curl --verbose --data '{ "name": "john smith", "title": "HR Officer" }' --header "Content-Type: application/json" --request POST http://localhost:8080/v2/employees
```

> **Endpoint response example:**

```
> POST /v2/employees HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.83.1
> Accept: */*
> Content-Type: application/json
> Content-Length: 47
>

< HTTP/1.1 201 Created
< Server: Apache-Coyote/1.1
< Content-Length: 0
< Date: Mon, 09 Jan 2023 06:03:50 GMT
```

***

## Negative Scenario:

### [`Backend-System::EmployeeControllerV2.save()`](https://github.com/muhamed-hassan/system_integration_poc/blob/master/backend_system/src/main/java/poc/interfaces/rest/controllers/EmployeeControllerV2.java)

### [`Client-System::BaseClientV2.post()`](https://github.com/muhamed-hassan/system_integration_poc/blob/master/client_system/src/main/java/poc/integration/clients/BaseClientV2.java)

- Controller: `EmployeeControllerV2`
- POST  `/v2/employees`
- Request:
  - Body: `{name: text, title: text}`
  - Headers:
    - Content-Type: `application/json`
- Response:
  - HttpStatus: 400

> **Endpoint request example:**

```
curl --verbose --data '{ "name": "", "title": "HR Officer" }' --header "Content-Type: application/json" --request POST http://localhost:8080/v2/employees
```

> **Endpoint response example:**

```
> POST /v2/employees HTTP/1.1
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
< Date: Mon, 09 Jan 2023 06:08:17 GMT
< Connection: close
< {"error":"name is required"}
```

***

### [`Backend-System::EmployeeControllerV2.doServerErrorWithPOST()`](https://github.com/muhamed-hassan/system_integration_poc/blob/master/backend_system/src/main/java/poc/interfaces/rest/controllers/EmployeeControllerV2.java)

### [`Client-System::BaseClientV2.post()`](https://github.com/muhamed-hassan/system_integration_poc/blob/master/client_system/src/main/java/poc/integration/clients/BaseClientV2.java)

- Controller: `EmployeeControllerV2`
- POST  `/v2/employees/server_error`
- Request:
  - Body: `{name: text, title: text}`
  - Headers:
    - Content-Type: `application/json`
- Response:
  - Body: `{error: text}`
  - HttpStatus: 500

> **Endpoint request example:**

```
curl --verbose --data '{ "name": "john smith", "title": "HR Officer" }' --header "Content-Type: application/json" --request POST http://localhost:8080/v2/employees/server_error
```

> **Endpoint response example:**

```
> POST /v2/employees/server_error HTTP/1.1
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
< Date: Mon, 09 Jan 2023 06:15:59 GMT
< Connection: close
< {"error":"forced exception => doServerErrorWithPOST()"}
```

***

### [`Backend-System::EmployeeControllerV2.doOtherErrorWithPOST()`](https://github.com/muhamed-hassan/system_integration_poc/blob/master/backend_system/src/main/java/poc/interfaces/rest/controllers/EmployeeControllerV2.java)

### [`Client-System::BaseClientV2.post()`](https://github.com/muhamed-hassan/system_integration_poc/blob/master/client_system/src/main/java/poc/integration/clients/BaseClientV2.java)

- Controller: `EmployeeControllerV2`
- POST  `/v2/employees/other_error`
- Request:
  - Body: `{name: text, title: text}`
  - Headers:
    - Content-Type: `application/json`
- Response:
  - HttpStatus: 408

> **Endpoint request example:**

```
curl --verbose --data '{ "name": "john smith", "title": "HR Officer" }' --header "Content-Type: application/json" --request POST http://localhost:8080/v2/employees/other_error
```

> **Endpoint response example:**

```
> POST /v2/employees/other_error HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.83.1
> Accept: */*
> Content-Type: application/json
> Content-Length: 47
>

< HTTP/1.1 408 Request Timeout
< Server: Apache-Coyote/1.1
< Content-Length: 0
< Date: Mon, 09 Jan 2023 06:20:09 GMT
< Connection: close
```