- Controller: `ControllerName` **[`Hint`](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/bind/annotation/RestController.html)**
- [HttpMethod](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol#Request_methods)  Endpoint-URI **[`Hint`](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/bind/annotation/RequestMapping.html)**
- [Request:](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol#Request_syntax)
  - [Query String](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/bind/annotation/RequestParam.html) if any: `Key_1=value_1& ..& Key_N=value_N`
  - [Body](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/bind/annotation/RequestBody.html) if any: `{fieldName_1: fieldDataType_1, .., fieldName_N: fieldDataType_N}` **[`Hint`](https://en.wikipedia.org/wiki/JSON)**
    - Validation requirement per field if any: as a list
  - [Headers](https://en.wikipedia.org/wiki/List_of_HTTP_header_fields): as a list
- [Response:](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol#Response_syntax)
  - [Body](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/http/ResponseEntity.html) if any: `{fieldName_1: fieldDataType_1, .., fieldName_N: fieldDataType_N}` **[`Hint`](https://en.wikipedia.org/wiki/JSON)**
  - [Headers](https://en.wikipedia.org/wiki/List_of_HTTP_header_fields) if any: as a list
  - [HttpStatus:](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/http/ResponseEntity.html) [HttpStatusNumber](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes) 
- Data storage READ/ WRITE[[TX](https://en.wikipedia.org/wiki/Database_transaction)] [**`Hint`**](https://docs.spring.io/spring-data/jpa/docs/current/reference/html/)
  - Details about required operations over the data storage
  - READ => No need to use DB transactions 
  - WRITE => You have to use a DB transaction. [**`Hint`**](https://github.com/muhamed-hassan/system_integration_poc/wiki/DB-WRITE%5BTX%5D)
- Semi data storage WRITE using [message brokers](https://en.wikipedia.org/wiki/Message_broker)
  - WRITE => You have to produce a message to a message broker to be processed later (**[Request/Reply Pattern](https://www.enterpriseintegrationpatterns.com/RequestReplyJmsExample.html)**). [**`Hint`**](https://github.com/muhamed-hassan/messaging-poc/wiki)

***

**`Hint:`** Nice to check [this](https://en.wikipedia.org/wiki/Data_type) regarding data types.
