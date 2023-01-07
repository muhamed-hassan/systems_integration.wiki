# [GET](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol#Request_methods) 

***
***

**Backend-System::EmployeeControllerV2.findById()**

**Client-System::BaseClientV2.get()**

- Controller: `EmployeeControllerV2`
- GET  `/v2/employees/{id}`
  - id => int32
- Request:
  - Headers:
    - Accept: `application/json`
- Response:
  - Body: `{id: int32, name: text, title: text}`
  - HttpStatus: 200

***

**Backend-System::EmployeeControllerV2.findByPage()**

**Client-System::BaseClientV2.get()**

- Controller: `EmployeeControllerV2`
- GET  `/v2/employees`
- Request:
  - Query String: `pageNumber=pageNumberValue[int32]&pageSize=pageSizeValue[int32]`
  - Body: NONE
- Response:
  - Body: List of SavedEmployee `[{id: int32, name: text, title: text}, ...]`
  - HttpStatus: 200

***

**Backend-System::EmployeeControllerV2.doServerErrorWithGET()**

**Client-System::BaseClientV2.get()**

- Controller: `EmployeeControllerV2`
- GET  `/v2/employees/server_error`
- Request:
  - Body: NONE
- Response:
  - Body: `{"error": "forced exception => doServerErrorWithGET()"}`
  - HttpStatus: 500

***

**Backend-System::EmployeeControllerV2.doOtherErrorWithGET()**

**Client-System::BaseClientV2.get()**

- Controller: `EmployeeControllerV2`
- GET  `/v2/employees/other_error`
- Request:
  - Body: NONE
- Response:
  - Body: NONE
  - HttpStatus: 408