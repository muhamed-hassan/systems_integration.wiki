![the_last_knight_of_the_ruined_throne_by_socialgatheringstar_di8xi91-414w-2x](https://github.com/user-attachments/assets/bf8f1b7d-0836-4522-8677-db0de51b4243)

- **Controller:** `ControllerName` [`Hint`](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/bind/annotation/RestController.html)
- **[HttpMethod](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol#Request_methods)**  Endpoint-URI [`Hint`](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/bind/annotation/RequestMapping.html)
- **[Request:](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol#Request_syntax)** [`Hint`](https://en.wikipedia.org/wiki/Media_type)
  - [Query String](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/bind/annotation/RequestParam.html) if any: `key_1=value_1& ..& key_N=value_N`
    - key_1 => data type
    - ..
    - key_N => data type
  - [Body](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/bind/annotation/RequestBody.html) if any: `{fieldName_1: fieldDataType_1, .., fieldName_N: fieldDataType_N}` [`Hint`](https://en.wikipedia.org/wiki/JSON)
    - Validation requirement per field if any: as a list
  - [Headers](https://en.wikipedia.org/wiki/List_of_HTTP_header_fields): as a list
- **[Response:](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol#Response_syntax)**
  - [Body](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/http/ResponseEntity.html) if any: `{fieldName_1: fieldDataType_1, .., fieldName_N: fieldDataType_N}` [`Hint`](https://en.wikipedia.org/wiki/JSON)
  - [HttpStatus:](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/http/ResponseEntity.html) [HttpStatusNumber](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes) 
- **Data storage READ/ WRITE[[TX](https://en.wikipedia.org/wiki/Database_transaction)]** [`Hint`](https://docs.spring.io/spring-data/jpa/docs/current/reference/html/)
  - Details about required operations over the [data storage](https://github.com/muhamed-hassan/safe_planet/wiki/Data-storage-Guideline)
  - READ => No need to use DB transactions 
  - WRITE => You have to use a DB transaction. [`Hint`](https://github.com/muhamed-hassan/system_integration_poc/wiki/DB-WRITE%5BTX%5D)
- **Semi data storage WRITE using [message brokers](https://en.wikipedia.org/wiki/Message_broker) => Used for asynchronous processing purposes AKA unblocking behavior to avoid holding end-user that uses frontend-channels 📱 💻 for a long time**
  - WRITE => You have to produce a message to a [message broker](https://en.wikipedia.org/wiki/Message_broker) to be processed later ([Request/Reply Pattern](https://www.enterpriseintegrationpatterns.com/RequestReplyJmsExample.html)).

***

Nice to check [this](https://en.wikipedia.org/wiki/Data_type) regarding data types.
