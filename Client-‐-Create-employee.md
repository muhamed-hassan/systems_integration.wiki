![most_beautiful_mountain_scenery-wallpaper-3554x1999](https://github.com/user-attachments/assets/6f3808e3-cc70-45bf-8973-7a435fd69143)

***
***

- **Client:** `EmployeeClient`
- **POST** `/employees`
- **Request:**
  - Body: `{name: text, title: text}`
    - Constraints:
      - `name` is required
      - `title` is required 
  - Headers:
    - Content-Type: `application/json`
- **Response:**
  - HttpStatus: 201 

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