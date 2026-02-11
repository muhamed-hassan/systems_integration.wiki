![moraine-lake-wallpaper-3840x2160-mountain-landscape-high-resolution-6190](https://github.com/user-attachments/assets/c6d27468-1c8a-437a-a1d4-acf44f7c7c99)

***
***

- **Client:** `EmployeeClient`
- **GET**  `/employees/{id}`
  - id (Where it starts from 1) => unsigned int32
- **Request:**
  - Headers:
    - Accept: `application/json`
- **Response:**
  - Body: `{id: unsigned int32, name: text, title: text}`
  - HttpStatus: 200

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