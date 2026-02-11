![001](https://github.com/user-attachments/assets/6d4dd14b-9fb6-4494-89ab-de92fe1b6b93)

***
***

- **Controller:** `EmployeeController`
- **GET**  `/employees/{id}`
  - id (Where it starts from 1) => unsigned int32
- **Request:**
  - Headers:
    - Accept: `application/json`
- **Response:**
  - Body: `{id: unsigned int32, name: text, title: text}`
  - HttpStatus: 200
- **Data storage READ:**
  - Get employee by id

> **Endpoint request example:**

```
curl --verbose --header "Accept: application/json" --request GET http://localhost:8080/employees/1
```

> **Endpoint response example:**

```
> GET /employees/1 HTTP/1.1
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