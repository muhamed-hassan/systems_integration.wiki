![4k-mountain-fujjoqqen0rsvm76](https://github.com/user-attachments/assets/abca578d-e2ed-4933-9ad5-5e0725352098)

***
***

- **Controller:** `EmployeeController`
- **POST**  `/employees`
- **Request:**
  - Body: `{name: text, title: text}`
    - Constraints:
      - `name` is required
      - `title` is required 
  - Headers:
    - Content-Type: `application/json`
- **Response:**
  - HttpStatus: 201 
- **Data storage WRITE:**
  - Save new employee

> **Endpoint request example:**

```
curl --verbose --data '{ "name": "john smith", "title": "HR Officer" }' --header "Content-Type: application/json" --request POST http://localhost:8080/employees
```

> **Endpoint response example:**

```
> POST /employees HTTP/1.1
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