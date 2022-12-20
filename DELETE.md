# [DELETE](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol#Request_methods)

***
***

- DELETE  /v2/employees/{id}
- Request:
  - Body: 
    - NONE
- Response:
  - Body: NONE
  - HttpStatus: 204 

Backend-System::EmployeeControllerV2.deleteById()

Client-System::BaseClientV2.delete()

***

- DELETE  /v2/employees/client_error
- Request:
  - Body: 
    - NONE
- Response:
  - Body: NONE
  - HttpStatus: 400

Backend-System::EmployeeControllerV2.doClientErrorWithDELETE()

Client-System::BaseClientV2.delete()

***

- DELETE  /v2/employees/server_error
- Request:
  - Body: 
    - NONE
- Response:
  - Body: NONE
  - HttpStatus: 500

Backend-System::EmployeeControllerV2.doServerErrorWithDELETE()

Client-System::BaseClientV2.delete()

***

- DELETE  /v2/employees/other_error
- Request:
  - Body: 
    - NONE
- Response:
  - Body: NONE
  - HttpStatus: 408

Backend-System::EmployeeControllerV2.doOtherErrorWithDELETE()

Client-System::BaseClientV2.delete()
