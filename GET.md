# [GET](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol#Request_methods) 

***
***

### [`Backend-System::EmployeeControllerV2.findById()`](https://github.com/muhamed-hassan/system_integration_poc/blob/master/backend_system/src/main/java/poc/interfaces/rest/controllers/EmployeeControllerV2.java)

### [`Client-System::BaseClientV2.get()`](https://github.com/muhamed-hassan/system_integration_poc/blob/master/client_system/src/main/java/poc/integration/clients/BaseClientV2.java)

- Controller: `EmployeeControllerV2`
- GET  `/v2/employees/{id}`
  - id => int32
- Request:
  - Headers:
    - Accept: `application/json`
- Response:
  - Body: `{id: int32, name: text, title: text}`
  - HttpStatus: 200

> **Endpoint request example:**

```
curl --verbose --header "Accept: application/json" --request GET http://localhost:8080/v2/employees/1
```

> **Endpoint response example:**

```
> GET /v2/employees/1 HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.83.1
> Accept: application/json
>

< HTTP/1.1 200 OK
< Server: Apache-Coyote/1.1
< Content-Type: application/json;charset=UTF-8
< Transfer-Encoding: chunked
< Date: Sat, 07 Jan 2023 13:54:07 GMT
< {"id":1,"name":"name _ 1","title":"title _ 1"}
```

***

### [`Backend-System::EmployeeControllerV2.findByPage()`](https://github.com/muhamed-hassan/system_integration_poc/blob/master/backend_system/src/main/java/poc/interfaces/rest/controllers/EmployeeControllerV2.java)

### [`Client-System::BaseClientV2.get()`](https://github.com/muhamed-hassan/system_integration_poc/blob/master/client_system/src/main/java/poc/integration/clients/BaseClientV2.java)

- Controller: `EmployeeControllerV2`
- GET  `/v2/employees`
- Request:
  - Query String: `pageNumber=pageNumberValue&pageSize=pageSizeValue`
    - pageNumber (Where **pageNumber** starts from 1) => int32
    - pageSize (Where **pageNumber** starts from 1) => int32
  - Headers:
    - Accept: `application/json`
- Response:
  - Body: `[{id: int32, name: text, title: text}, ...]`
  - HttpStatus: 200

> **Endpoint request example:**

```
curl --verbose --header "Accept: application/json" --request GET -G -d 'pageNumber=1' -d 'pageSize=10' http://localhost:8080/v2/employees
```

> **Endpoint response example:**

```
> GET /v2/employees?pageNumber=1&pageSize=10 HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.83.1
> Accept: application/json
>

< HTTP/1.1 200 OK
< Server: Apache-Coyote/1.1
< Content-Type: application/json;charset=UTF-8
< Transfer-Encoding: chunked
< Date: Sat, 07 Jan 2023 14:25:39 GMT
< [{"id":1,"name":"name _ 1","title":"title _ 1"},{"id":2,"name":"name _ 2","title":"title _ 2"},{"id":3,"name":"name _ 3","title":"title _ 3"},{"id":4,"name":"name _4","title":"title _ 4"},{"id":5,"name":"name _ 5","title":"title _ 5"},{"id":6,"name":"name _ 6","title":"title _ 6"},{"id":7,"name":"name _ 7","title":"title _ 7"}, {"id":8,"name":"name _ 8","title":"title _ 8"},{"id":9,"name":"name _ 9","title":"title _ 9"},{"id":10,"name":"name _ 10","title":"title _ 10"}]
```

***

### [`Backend-System::EmployeeControllerV2.doServerErrorWithGET()`](https://github.com/muhamed-hassan/system_integration_poc/blob/master/backend_system/src/main/java/poc/interfaces/rest/controllers/EmployeeControllerV2.java)

### [`Client-System::BaseClientV2.get()`](https://github.com/muhamed-hassan/system_integration_poc/blob/master/client_system/src/main/java/poc/integration/clients/BaseClientV2.java)

- Controller: `EmployeeControllerV2`
- GET  `/v2/employees/server_error`
- Request:
  - Headers:
    - Accept: `application/json`
- Response:
  - Body: `{error: text}`
  - HttpStatus: 500

> **Endpoint request example:**

```
curl --verbose --header "Accept: application/json" --request GET http://localhost:8080/v2/employees/server_error
```

> **Endpoint response example:**

```
> GET /v2/employees/server_error HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.83.1
> Accept: application/json
>

< HTTP/1.1 500 Internal Server Error
< Server: Apache-Coyote/1.1
< Content-Type: application/json;charset=UTF-8
< Transfer-Encoding: chunked
< Date: Sun, 08 Jan 2023 06:58:33 GMT
< Connection: close
< {"error":"forced exception => doServerErrorWithGET()"}
```

***

### [`Backend-System::EmployeeControllerV2.doOtherErrorWithGET()`](https://github.com/muhamed-hassan/system_integration_poc/blob/master/backend_system/src/main/java/poc/interfaces/rest/controllers/EmployeeControllerV2.java)

### [`Client-System::BaseClientV2.get()`](https://github.com/muhamed-hassan/system_integration_poc/blob/master/client_system/src/main/java/poc/integration/clients/BaseClientV2.java)

- Controller: `EmployeeControllerV2`
- GET  `/v2/employees/other_error`
- Request:
  - Headers:
    - Accept: `application/json`
- Response:
  - HttpStatus: 408

> **Endpoint request example:**

```
curl --verbose --header "Accept: application/json" --request GET http://localhost:8080/v2/employees/other_error
```

> **Endpoint response example:**

```
> GET /v2/employees/other_error HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.83.1
> Accept: application/json
>

< HTTP/1.1 408 Request Timeout
< Server: Apache-Coyote/1.1
< Content-Length: 0
< Date: Sun, 08 Jan 2023 07:07:32 GMT
< Connection: close
```