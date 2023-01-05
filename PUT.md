# [PUT](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol#Request_methods)

***
***

**Backend-System::EmployeeControllerV2.updateById()**

**Client-System::BaseClientV2.put()**

- Controller: `EmployeeControllerV2`
- PUT  `/v2/employees/{id}`
- Request:
  - Body: NewEmployee `{name: text, title: text}`
  - Request Headers:
    - Content-Type: `application/json`
- Response:
  - Body: NONE
  - HttpStatus: 204 

***

**Backend-System::EmployeeControllerV2.doServerErrorWithPUT()**

**Client-System::BaseClientV2.put()**

- Controller: `EmployeeControllerV2`
- PUT  `/v2/employees/server_error`
- Request:
  - Body: NewEmployee `{name: text, title: text}`
  - Request Headers:
    - Content-Type: `application/json`
- Response:
  - Body: `{"error": "forced exception => doServerErrorWithPUT()"}`
  - HttpStatus: 500

***

**Backend-System::EmployeeControllerV2.doOtherErrorWithPUT()**

**Client-System::BaseClientV2.put()**

- Controller: `EmployeeControllerV2`
- PUT  `/v2/employees/other_error`
- Request:
  - Body: NewEmployee `{name: text, title: text}`
  - Request Headers:
    - Content-Type: `application/json`
- Response:
  - Body: NONE
  - HttpStatus: 408
