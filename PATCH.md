# [PATCH](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol#Request_methods)

***
***

- PATCH  /v2/employees/{id}
- Request:
  - Body: 
    - NewEmployee `{name: text, title: text}`
- Response:
  - Body: NONE
  - HttpStatus: 204 

Backend-System::EmployeeControllerV2.updateById()

Client-System::BaseClientV2.patch()

***

- PATCH  /v2/employees/client_error
- Request:
  - Body: 
    - NewEmployee `{name: text, title: text}`
- Response:
  - Body: NONE
  - HttpStatus: 400

Backend-System::EmployeeControllerV2.doClientErrorWithPATCH()

Client-System::BaseClientV2.patch()

***

- PATCH  /v2/employees/server_error
- Request:
  - Body: 
    - NewEmployee `{name: text, title: text}`
- Response:
  - Body: NONE
  - HttpStatus: 500

Backend-System::EmployeeControllerV2.doServerErrorWithPATCH()

Client-System::BaseClientV2.patch()

***

- PATCH  /v2/employees/other_error
- Request:
  - Body: 
    - NewEmployee `{name: text, title: text}`
- Response:
  - Body: NONE
  - HttpStatus: 408

Backend-System::EmployeeControllerV2.doOtherErrorWithPATCH()

Client-System::BaseClientV2.patch()
