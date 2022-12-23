# [PUT](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol#Request_methods)

***
***

- PUT  /v2/employees/{id}
- Request:
  - Body: 
    - NewEmployee `{name: text, title: text}`
- Response:
  - Body: NONE
  - HttpStatus: 204 

Backend-System::EmployeeControllerV2.updateById()

Client-System::BaseClientV2.put()

***

- PUT  /v2/employees/server_error
- Request:
  - Body: 
    - NewEmployee `{name: text, title: text}`
- Response:
  - Body: `{"error": "forced exception => doServerErrorWithPUT()"}`
  - HttpStatus: 500

Backend-System::EmployeeControllerV2.doServerErrorWithPUT()

Client-System::BaseClientV2.put()

***

- PUT  /v2/employees/other_error
- Request:
  - Body: 
    - NewEmployee `{name: text, title: text}`
- Response:
  - Body: NONE
  - HttpStatus: 408

Backend-System::EmployeeControllerV2.doOtherErrorWithPUT()

Client-System::BaseClientV2.put()
