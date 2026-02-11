DNS of restful web service: `localhost:8080`

***

- **Client:** `EmployeeClient`
- **POST** `/employees`
- **Request:**
  - Body: `{name: text, title: text}`
    - Constraints:
      - `name` is required
      - `title` is required 
  - Headers:
    - Content-Type: `application/json`
- **Response:**
  - HttpStatus: 201 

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

***

- **Client:** `EmployeeClient`
- **GET**  `/employees?pageIndex=pageIndexValue`
- **Request:**
  - Query String: `pageIndex=pageIndexValue`
    - pageIndex (Where it starts from 0) => unsigned int32
  - Headers:
    - Accept: `application/json`
- **Response:**
  - Body: `{data: [{id: unsigned int32, name: text, title: text}, ...], firstPage: boolean, lastPage: boolean}`
  - HttpStatus: 200

***

- **Client:** `EmployeeClient`
- **PUT**  `/employees/{id}`
  - id (Where it starts from 1) => unsigned int32
- **Request:**
  - Body: `{title: text}`
    - Constraints:
      - `title` is required
  - Headers:
    - Content-Type: `application/json`
- **Response:**
  - HttpStatus: 204

***

- **Client:** `EmployeeClient`
- **DELETE**  `/employees/{id}`
  - id (Where it starts from 1) => unsigned int32
- **Request:**
- **Response:**
  - HttpStatus: 204 