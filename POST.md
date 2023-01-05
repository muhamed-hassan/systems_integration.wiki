# [POST](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol#Request_methods)

***
***

**Backend-System::EmployeeControllerV2.save()**

**Client-System::BaseClientV2.post()**

- Controller: `EmployeeControllerV2`
- POST  `/v2/employees`
- Request:
  - Body: NewEmployee `{name: text, title: text}`
  - Request Headers:
    - Content-Type: `application/json`
- Response:
  - Body: NONE
  - HttpStatus: 201 

***

**Backend-System::EmployeeControllerV2.doServerErrorWithPOST()**

**Client-System::BaseClientV2.post()**

- Controller: `EmployeeControllerV2`
- POST  `/v2/employees/server_error`
- Request:
  - Body: NewEmployee `{name: text, title: text}`
  - Request Headers:
    - Content-Type: `application/json`
- Response:
  - Body: `{"error": "forced exception => doServerErrorWithPOST()"}`
  - HttpStatus: 500

***

**Backend-System::EmployeeControllerV2.doOtherErrorWithPOST()**

**Client-System::BaseClientV2.post()**

- Controller: `EmployeeControllerV2`
- POST  `/v2/employees/other_error`
- Request:
  - Body: NewEmployee `{name: text, title: text}`
  - Request Headers:
    - Content-Type: `application/json`
- Response:
  - Body: NONE
  - HttpStatus: 408
