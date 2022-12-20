# [POST](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol#Request_methods)

***
***

- POST  /v2/employees
- Request:
  - Body: 
    - NewEmployee `{name: text, title: text}`
- Response:
  - Body: NONE
  - HttpStatus: 201 

Backend-System::EmployeeControllerV2.save()

Client-System::BaseClientV2.post()

***

- POST  /v2/employees/client_error
- Request:
  - Body: 
    - NewEmployee `{name: text, title: text}`
- Response:
  - Body: NONE
  - HttpStatus: 400

Backend-System::EmployeeControllerV2.doClientErrorWithPOST()

Client-System::BaseClientV2.post()

***

- POST  /v2/employees/server_error
- Request:
  - Body: 
    - NewEmployee `{name: text, title: text}`
- Response:
  - Body: NONE
  - HttpStatus: 500

Backend-System::EmployeeControllerV2.doServerErrorWithPOST()

Client-System::BaseClientV2.post()

***

- POST  /v2/employees/other_error
- Request:
  - Body: 
    - NewEmployee `{name: text, title: text}`
- Response:
  - Body: NONE
  - HttpStatus: 408

Backend-System::EmployeeControllerV2.doOtherErrorWithPOST()

Client-System::BaseClientV2.post()
