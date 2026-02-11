![lake_rocks_mountains-Best_Landscape_Wallpapers_1366x768](https://github.com/user-attachments/assets/76d561be-8084-4393-aeaf-f1f983db34b1)

***
***

- **Controller:** `EmployeeController`
- **GET**  `/employees?pageIndex=pageIndexValue`
- **Request:**
  - Query String: `pageIndex=pageIndexValue`
    - pageIndex (Where it starts from 0) => unsigned int32
  - Headers:
    - Accept: `application/json`
- **Response:**
  - Body: `{data: [{id: unsigned int32, name: text, title: text}, ...], firstPage: boolean, lastPage: boolean}`
  - HttpStatus: 200
- **Data storage READ:**
  - Get a page of employees

> **Endpoint request example:**

```
curl --verbose --header "Accept: application/json" --request GET http://localhost:8080/employees?pageIndex=0
```

> **Endpoint response example:**

```
> GET /employees?pageIndex=0 HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.83.1
> Accept: application/json
>

< HTTP/1.1 200 OK
< Server: Apache-Coyote/1.1
< Content-Type: application/json;charset=UTF-8
< Transfer-Encoding: chunked
< Date: Sat, 07 Jan 2023 14:25:39 GMT
< {"data": [{"id":1,"name":"name _ 1","title":"title _ 1"},{"id":2,"name":"name _ 2","title":"title _ 2"},{"id":3,"name":"name _ 3","title":"title _ 3"},{"id":4,"name":"name _4","title":"title _ 4"},{"id":5,"name":"name _ 5","title":"title _ 5"},{"id":6,"name":"name _ 6","title":"title _ 6"},{"id":7,"name":"name _ 7","title":"title _ 7"}, {"id":8,"name":"name _ 8","title":"title _ 8"},{"id":9,"name":"name _ 9","title":"title _ 9"},{"id":10,"name":"name _ 10","title":"title _ 10"}], "firstPage": true, "lastPage": false}
```