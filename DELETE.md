# [DELETE](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol#Request_methods)

***
***

**Backend-System::EmployeeControllerV2.deleteById()**

**Client-System::BaseClientV2.delete()**

- Controller: `EmployeeControllerV2`
- DELETE  `/v2/employees/{id}`
- Request:
  - Body: NONE
- Response:
  - Body: NONE
  - HttpStatus: 204 

***

**Backend-System::EmployeeControllerV2.doServerErrorWithDELETE()**

**Client-System::BaseClientV2.delete()**

- Controller: `EmployeeControllerV2`
- DELETE  `/v2/employees/server_error`
- Request:
  - Body: NONE
- Response:
  - Body: `{"error": "forced exception => doServerErrorWithDELETE()"}`
  - HttpStatus: 500

***

**Backend-System::EmployeeControllerV2.doOtherErrorWithDELETE()**

**Client-System::BaseClientV2.delete()**

- Controller: `EmployeeControllerV2`
- DELETE  `/v2/employees/other_error`
- Request:
  - Body: NONE
- Response:
  - Body: NONE
  - HttpStatus: 408
