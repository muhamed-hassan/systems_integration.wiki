![0Zb5z3](https://github.com/user-attachments/assets/3f177a44-2f64-405e-9af7-febebba0a4e7)

***
***

- **Controller:** `EmployeeController`
- **DELETE**  `/employees/{id}`
  - id (Where it starts from 1) => unsigned int32
- **Request:**
- **Response:**
  - HttpStatus: 204 
- **Data storage WRITE:**
  - Delete employee by id

> **Endpoint request example:**

```
curl --verbose --request DELETE http://localhost:8080/employees/1
```

> **Endpoint response example:**

```
> DELETE /employees/1 HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.83.1
> Accept: */*
>

< HTTP/1.1 204 No Content
< Server: Apache-Coyote/1.1
< Date: Mon, 09 Jan 2023 06:52:12 GMT
```