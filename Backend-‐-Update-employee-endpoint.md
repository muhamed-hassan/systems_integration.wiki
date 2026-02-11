![9QJCoO](https://github.com/user-attachments/assets/37a241ac-66a0-4f49-8250-1d27ab7d3ae8)

***
***

- **Controller:** `EmployeeController`
- **PUT**  `/employees/{id}`
  - id (Where it starts from 1) => unsigned int32
- **Request:**
  - Body: `{title: text}`
    - Constraints:
      - `title` is required
  - Headers:
    - Content-Type: `application/json`
- **Response:**
  - HttpStatus: 204
- **Data storage WRITE:**
  - Update employee using it's id 

> **Endpoint request example:**

```
curl --verbose --data '{ "title": "HR Officer" }' --header "Content-Type: application/json" --request PUT http://localhost:8080/employees/1
```

> **Endpoint response example:**

```
> PUT /employees/1 HTTP/1.1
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