# [DELETE](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol#Request_methods)

***
***

### [`Backend-System::EmployeeControllerV2.deleteById()`](https://github.com/muhamed-hassan/system_integration_poc/blob/master/backend_system/src/main/java/poc/interfaces/rest/controllers/EmployeeControllerV2.java)

### [`Client-System::BaseClientV2.delete()`](https://github.com/muhamed-hassan/system_integration_poc/blob/master/client_system/src/main/java/poc/integration/clients/BaseClientV2.java)

- Controller: `EmployeeControllerV2`
- DELETE  `/v2/employees/{id}`
  - id => int32
- Request:
- Response:
  - HttpStatus: 204 

> **Endpoint request example:**

```
curl --verbose --request DELETE http://localhost:8080/v2/employees/1
```

> **Endpoint response example:**

```
> DELETE /v2/employees/1 HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.83.1
> Accept: */*
>

< HTTP/1.1 204 No Content
< Server: Apache-Coyote/1.1
< Date: Mon, 09 Jan 2023 06:52:12 GMT
```

***

### [`Backend-System::EmployeeControllerV2.doServerErrorWithDELETE()`](https://github.com/muhamed-hassan/system_integration_poc/blob/master/backend_system/src/main/java/poc/interfaces/rest/controllers/EmployeeControllerV2.java)

### [`Client-System::BaseClientV2.delete()`](https://github.com/muhamed-hassan/system_integration_poc/blob/master/client_system/src/main/java/poc/integration/clients/BaseClientV2.java)

- Controller: `EmployeeControllerV2`
- DELETE  `/v2/employees/server_error`
- Request:
- Response:
  - Body: `{error: text}`
  - HttpStatus: 500

> **Endpoint request example:**

```
curl --verbose --request DELETE http://localhost:8080/v2/employees/server_error
```

> **Endpoint response example:**

```
> DELETE /v2/employees/server_error HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.83.1
> Accept: */*
>

< HTTP/1.1 500 Internal Server Error
< Server: Apache-Coyote/1.1
< Content-Type: application/json;charset=UTF-8
< Transfer-Encoding: chunked
< Date: Mon, 09 Jan 2023 06:53:38 GMT
< Connection: close
< {"error":"forced exception => doServerErrorWithDELETE()"}
```

***

### [`Backend-System::EmployeeControllerV2.doOtherErrorWithDELETE()`](https://github.com/muhamed-hassan/system_integration_poc/blob/master/backend_system/src/main/java/poc/interfaces/rest/controllers/EmployeeControllerV2.java)

### [`Client-System::BaseClientV2.delete()`](https://github.com/muhamed-hassan/system_integration_poc/blob/master/client_system/src/main/java/poc/integration/clients/BaseClientV2.java)

- Controller: `EmployeeControllerV2`
- DELETE  `/v2/employees/other_error`
- Request:
- Response:
  - HttpStatus: 408

> **Endpoint request example:**

```
curl --verbose --request DELETE http://localhost:8080/v2/employees/other_error
```

> **Endpoint response example:**

```
> DELETE /v2/employees/other_error HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.83.1
> Accept: */*
>

< HTTP/1.1 408 Request Timeout
< Server: Apache-Coyote/1.1
< Content-Length: 0
< Date: Mon, 09 Jan 2023 06:55:07 GMT
< Connection: close
```